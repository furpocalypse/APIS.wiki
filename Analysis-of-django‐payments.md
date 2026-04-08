This was a research and planning effort by @anadon to understand the capabilities of django-payments as a PayPal-capable payment abstraction layer.

---

# Plan: Migrate to django-payments PayPal Backend

---

## Context and Motivation

### What this changes and why

The project previously used two payment processors: Square (for in-person terminal payments) and a direct PayPal integration using PayPal's own server-side SDK (`paypalserversdk`). Both are being replaced.

**Square removal:** The Square payment API code is fully commented out with "Square support has been removed!" stubs. The physical infrastructure (SquareDevice model, terminal management views) is kept for now because it will be replaced by Zettle in a future ticket. Only the payment-processing code (charge, capture, refund, create_square_order) is stripped.

**Manual PayPal replacement:** The old PayPal flow used PayPal's JavaScript SDK (the "Pay with PayPal" popup/buttons component) combined with a custom backend using `paypalserversdk`. The frontend called two custom endpoints: `create_paypal_order` (to create an unpaid PayPal order and get its ID), then `checkout` (to capture the payment after the user approved it). This two-step JS-driven flow is being replaced by a simpler server-side redirect flow provided by `django-payments`.

**Why `django-payments`?** It provides a standard abstraction over multiple payment processors (PayPal, Stripe, etc.) via a uniform API. The provider's backend handles:
- Constructing the PayPal order via server-side REST API
- Redirecting the user to PayPal for approval
- Executing the payment via server-side REST API when the user returns from PayPal
- Updating payment status when payment is confirmed or rejected

This means we no longer need to manage PayPal's OAuth token lifecycle, order creation API calls, or capture API calls ourselves.

### Current breakage (why this work is urgent)

All three checkout flows are currently non-functional:
1. **Attendee checkout** (`checkout.html`): Template uses `{% url 'registration:paypalcreate' %}` in JavaScript, but no URL pattern with that name exists → Django raises `NoReverseMatch` when the page loads. Page is completely broken.
2. **Dealer checkout** (`dealer-checkout.html`): Includes `{% static 'js/payments.js' %}` but that file does not exist → 404 at runtime, no payment button.
3. **Upgrade checkout** (`upgrade-checkout.html`): Same problem — references non-existent `payments.js`.
4. **`do_checkout` function**: Recently had `paypal_order_id` added as its first parameter, but `dealers.py` and `upgrade.py` still call the old 7-argument signature → `TypeError` if those views are reached.

Additionally, `checkout.html` has a pre-existing `KeyError` bug: `pbill = post_data["billingData"]` is evaluated before the zero-total check, but zero-total checkout sends an empty POST body (no `billingData` key).

---

## Security Architecture

### Why order completion uses a signal, not the redirect URL

Payment systems have two separate concerns:
1. **User navigation** — where to send the browser after PayPal's flow completes
2. **Business logic** — when to actually mark the order as paid and send confirmation emails

The PayPal redirect URL (`get_success_url()`) addresses only concern #1. It is a browser redirect URL — the user's browser is sent there after payment processing completes. It is **not** a webhook or server callback. This distinction matters for security:

- If order completion logic were in the `payment_success` view, an attacker who knows any payment ID (e.g., from a previous order) could directly GET `/registration/payment/123/success/` and trigger an email + mark the order complete without paying.

The correct approach is to use `payments.signals.status_changed` (provided by django-payments). This signal is fired by django-payments' `process_data()` view after it has verified the payment with PayPal's REST API. Only at that point do we update the order status and send emails. The `payment_success` view is purely navigation — it redirects the user to the appropriate "done" page, nothing more.

### Payment verification via REST API

django-payments does **not** use IPN (Instant Payment Notification) webhooks. The PayPal provider uses a **synchronous redirect-and-verify flow**. Here is how it works:

1. After the user approves payment on PayPal.com, PayPal redirects the user's **browser** to `https://{PAYMENT_HOST}/payments/process/<uuid:token>/?token={paypal_id}&PayerID={payer_id}` (already wired in `fm_eventmanager/urls.py` via `path('payments/', include('payments.urls'))`).

2. django-payments' `process_data()` view (decorated with `@csrf_exempt` and `@atomic`) receives this browser redirect and calls the PayPal provider's `process_data()` method.

3. The provider extracts the `PayerID` from the query string and makes a **server-to-server REST API call** to PayPal (`POST /v1/payments/payment/{id}/execute/`) to execute (finalize) the payment. This is an OAuth2-authenticated call using the `client_id` and `secret`.

4. If PayPal's API confirms success, the provider calls `payment.change_status(PaymentStatus.CONFIRMED)`, which sets `captured_amount = total` and emits the `status_changed` signal.

5. Our signal handler (in `apps.py`) receives the signal, updates the Order to `Completed`, and dispatches flow-specific actions (emails via Celery).

6. After the signal handler returns, `process_data()` returns a redirect response to `get_success_url()` — sending the user's browser to our `payment_success` view.

**Key timing guarantee:** Steps 2–6 happen synchronously within a single HTTP request (the browser redirect from PayPal). By the time the user's browser reaches `payment_success`, the Order is already `Completed` and emails are already queued. There is no race condition between a webhook and a redirect — everything happens in sequence.

**If the user cancels on PayPal:** PayPal redirects the browser to the same `process_data()` URL but without a `PayerID` query parameter. The provider detects this, calls `payment.change_status(PaymentStatus.REJECTED)`, and redirects to `get_failure_url()`.

**If the user closes their browser on PayPal:** The browser redirect never reaches `process_data()`. The Payment stays in `WAITING` status and the Order stays `PENDING`. See the "Abandoned Payment Handling" section below for the cleanup strategy.

### The `extra_data` field for flow routing

Each payment's `extra_data` JSON field stores `{'flow': 'registration'}` (or `'dealer'`, `'dealer_assistant'`, `'upgrade'`). This tells the signal handler which flow-specific actions to take after confirmation (which emails to send, which other models to update). It survives the PayPal redirect round-trip because it's stored in the database, not in the user's session (which gets cleared before the redirect).

---

## PayPal Account Setup

### PayPal.com configuration

1. **Create a REST API app** at https://developer.paypal.com/dashboard/applications/
   - Create a sandbox app first for development/testing
   - Create a separate production (live) app for real payments
   - Each app provides a `client_id` and `secret`

2. **No return URL configuration is needed in the PayPal dashboard.** The django-payments PayPal provider sends the return URL dynamically with each payment creation request. The return URL is constructed as `https://{PAYMENT_HOST}/payments/process/<uuid:token>/` using the `PAYMENT_HOST` and `PAYMENT_USES_SSL` Django settings.

3. **No webhook or IPN configuration is needed.** The django-payments PayPal provider does not use webhooks or IPN. All payment verification happens synchronously via REST API calls during the user's browser redirect back from PayPal. Do not configure PayPal webhooks unless they are needed for a separate integration.

### Django configuration

The following settings must exist in `settings.py` (they are already present at lines 256–270):

```python
PAYMENT_HOST = os.getenv('PAYMENT_HOST', 'localhost:8000')
PAYMENT_USES_SSL: bool = True
PAYMENT_MODEL = 'registration.models.Payment'
PAYMENT_VARIANTS: dict[str, tuple[str, dict[str, Any]]] = {
    'paypal': (
        'payments.paypal.PaypalProvider',
        {
            'client_id': PAYPAL_CLIENT_ID,
            'secret': PAYPAL_CLIENT_SECRET,
            'endpoint': os.getenv('PAYPAL_ENDPOINT', 'https://api.sandbox.paypal.com'),
            'capture': True,
        }
    )
}
```

**`PAYMENT_HOST`** must match the publicly accessible domain where the app is deployed (e.g., `registration.furpocalypse.com`). If this is `localhost:8000` in production, PayPal will redirect users to `https://localhost:8000/payments/process/...` — which will fail. Make this an environment variable.

**`endpoint`** must match the PayPal environment:
- Sandbox: `https://api.sandbox.paypal.com`
- Production: `https://api.paypal.com`

**Note:** PayPal's current documentation specifies `api-m.sandbox.paypal.com` and `api-m.paypal.com` as the canonical endpoints. The older `api.*` hostnames still work and are what django-payments' `PaypalProvider` defaults to internally. Use the `api.*` form for compatibility with django-payments.

Make this an environment variable so sandbox/production can be switched without code changes.

**`capture: True`** means django-payments captures the payment immediately when the user approves it on PayPal. This matches the old PayPal SDK behavior which used `CheckoutPaymentIntent.CAPTURE`. With `capture: False`, django-payments would only pre-authorize (hold funds) and require a separate `payment.capture()` call later.

The `payments/` URL include in `fm_eventmanager/urls.py` (line 21) is already configured:
```python
path('payments/', include('payments.urls')),
```
This provides the `payments/process/<uuid:token>/` callback URL that PayPal redirects users to.

---

## Abandoned Payment Handling

### The problem

If a user clicks "Pay with PayPal", is redirected to PayPal.com, but then closes their browser (or their network drops) before PayPal redirects them back to `payments/process/<token>/`, the following happens:
- The `Payment` object stays in `WAITING` status indefinitely
- The associated `Order` stays in `PENDING` status
- No automatic notification or cleanup occurs — the provider has no webhook fallback
- If the user's checkout used a discount code, that discount slot is consumed but the order is never completed

### Recommended mitigation — management command

Create `registration/management/commands/expire_stale_payments.py`:

```python
"""
Expire Payment objects that have been in WAITING status longer than a threshold.

These represent users who were redirected to PayPal but never completed the flow
(closed browser, lost connection, etc.). Since the django-payments PayPal provider
has no webhook/IPN fallback, these payments will never be confirmed automatically.

Run via cron, e.g.: */30 * * * * python manage.py expire_stale_payments
"""
import logging
from datetime import timedelta

from django.core.management.base import BaseCommand
from django.utils import timezone
from payments import PaymentStatus, get_payment_model

logger = logging.getLogger(__name__)


class Command(BaseCommand):
    help = "Expire stale WAITING payments older than the configured threshold"

    def add_arguments(self, parser):
        parser.add_argument(
            '--hours',
            type=int,
            default=2,
            help='Mark WAITING payments older than this many hours as REJECTED (default: 2)',
        )
        parser.add_argument(
            '--dry-run',
            action='store_true',
            help='Report what would be expired without making changes',
        )

    def handle(self, *args, **options):
        Payment = get_payment_model()
        cutoff = timezone.now() - timedelta(hours=options['hours'])

        stale = Payment.objects.filter(
            status=PaymentStatus.WAITING,
            created__lt=cutoff,
        ).select_related('order')

        count = stale.count()
        if count == 0:
            self.stdout.write("No stale payments found.")
            return

        self.stdout.write(f"Found {count} stale WAITING payment(s) older than {options['hours']}h.")

        if options['dry_run']:
            for payment in stale:
                self.stdout.write(f"  Would expire: Payment {payment.pk} (Order {payment.order_id})")
            return

        for payment in stale:
            order = payment.order
            logger.info(
                "Expiring stale payment %s (order %s, created %s)",
                payment.pk, payment.order_id, payment.created,
            )
            payment.change_status(PaymentStatus.REJECTED, message="Expired: user did not return from PayPal")

            if order and order.status == 'Pending':
                order.status = 'Failed'
                order.save()

                # Reclaim discount slot if one was consumed
                if order.discount:
                    order.discount.used = max(0, order.discount.used - 1)
                    order.discount.save()

        self.stdout.write(self.style.SUCCESS(f"Expired {count} stale payment(s)."))
```

Schedule this to run periodically (e.g., every 30 minutes) via cron or a Celery beat schedule, following the pattern of the existing `cron_metrics.py` management command.

---

## Step 1: Update `Payment` model — `registration/models.py`

### What and why

The `Payment` model inherits from `BasePayment` (provided by django-payments). `BasePayment` defines the standard fields (`total`, `currency`, `billing_*`, `status`, `extra_data`, etc.) and methods that you should implement. Two are required (`get_success_url` and `get_failure_url` raise `NotImplementedError`), and one should be implemented for PayPal to display line items (`get_purchased_items` defaults to `[]`):

**`get_success_url()` and `get_failure_url()`**
These return the absolute URL where PayPal redirects the user after they approve or cancel the payment. They use Django's `reverse()` to generate the URL by name, so URL changes in `urls.py` automatically propagate here without hardcoding paths.

```python
def get_success_url(self) -> str:
    return reverse('registration:payment_success', kwargs={'payment_id': self.pk})

def get_failure_url(self) -> str:
    return reverse('registration:payment_failed', kwargs={'payment_id': self.pk})
```

**`get_purchased_items()`**
This method is called by django-payments when constructing the PayPal order. It must return an iterable of `PurchasedItem` objects describing what the user is buying. PayPal uses these to display a line-item receipt on their checkout page, and the sum of all `PurchasedItem.price * quantity` must equal `payment.total`.

The implementation yields a single line item representing the entire order total:

```python
def get_purchased_items(self) -> Iterable[PurchasedItem]:
    yield PurchasedItem(
        name=f"Registration Order {self.order.reference}" if self.order else "Registration",
        sku=str(self.order.pk) if self.order else "0",
        quantity=1,
        price=self.total,
        currency=self.currency,
        # PurchasedItem also accepts an optional `tax_rate` field (defaults to None)
    )
```

**Why a single line item instead of individual items per attendee?**

The natural approach would be to iterate `self.order.orderitem_set.all()` and yield one `PurchasedItem` per attendee/badge. However, calculating the price of each `OrderItem` requires calling `get_line_item_total()`, which lives in `registration/views/ordering.py`. Django's application architecture prohibits importing from `views/` into `models/` — this would create a circular import (models → views → models).

The single-item approach is correct and safe: `self.total` is already validated and stored at payment creation time in `do_checkout`, so the PayPal total will always match what was charged. The trade-off is that PayPal's receipt shows one line item ("Registration Order ABC123") rather than per-attendee detail, which is an acceptable UX simplification.

**The `order` ForeignKey**

```python
order = models.ForeignKey(
    'Order',
    null=True,
    blank=True,
    on_delete=models.SET_NULL,
    related_name='payments',
)
```

Links the `Payment` (payment-processor record) to the `Order` (business record). `null=True, blank=True` is required because `BasePayment` may create `Payment` instances internally without an order context (e.g., during form processing). `on_delete=models.SET_NULL` means deleting an `Order` sets `payment.order = None` rather than cascading to delete the payment record — preserving the payment audit trail.

The string `'Order'` (not the class directly) avoids a forward-reference import issue since `Order` is defined earlier in the same file but the relationship declaration needs to reference it by name.

**New imports needed at top of `models.py`:**
```python
import json                      # for Payment.extra_data parsing (needed in apps.py signal handler too)
from django.urls import reverse  # for get_success_url / get_failure_url
```

---

## Step 2: Add signal handler — `registration/apps.py`

### What and why

`apps.py` contains the `AppConfig` for the `registration` Django app. Its `ready()` method is called once when Django starts up and all apps are loaded — it is the correct place to connect signal receivers. Connecting signals here (rather than at module import time) avoids import order issues during Django startup.

### How signal connection works

```python
from django.apps import AppConfig


class RegistrationConfig(AppConfig):
    name = "registration"

    def ready(self):
        from payments.signals import status_changed
        from django.dispatch import receiver
        from payments import PaymentStatus

        @receiver(status_changed)
        def on_payment_status_changed(sender, instance, **kwargs):
            import json
            payment = instance
            order = payment.order
            if not order:
                return   # Safety: not all Payments have an Order (e.g., test payments)

            if payment.status == PaymentStatus.CONFIRMED and order.status == 'Pending':
                order.status = 'Completed'
                order.save()
                flow = json.loads(payment.extra_data or '{}').get('flow', 'registration')
                _dispatch_payment_success(order, flow)

            elif payment.status in (PaymentStatus.REJECTED, PaymentStatus.ERROR) and order.status == 'Pending':
                order.status = 'Failed'
                order.save()
```

**`PaymentStatus.CONFIRMED`** is a string constant `'confirmed'` defined in django-payments. Cross-reference: `Order.PENDING = 'Pending'` and `Order.COMPLETED = 'Completed'` are the string values from `registration/models.py`. The guard `order.status == 'Pending'` makes the handler idempotent — if the signal fires twice (e.g., duplicate call), the second call is a no-op because the order is already `Completed`.

**`_dispatch_payment_success`** is a module-level helper (not a method) in `apps.py` that dispatches flow-specific email and model-update logic:

```python
def _dispatch_payment_success(order, flow):
    """
    Send flow-specific notifications after payment confirmation.
    Called from the status_changed signal handler.
    Uses lazy imports to avoid circular dependencies at module load time.

    All email sending uses Celery async tasks (not synchronous calls) because
    this function runs inside process_data(), which is an HTTP request handler.
    Blocking on SMTP here would delay the user's redirect to the success page.
    """
    from registration import tasks
    if flow == 'registration':
        # Celery async task — sends the registration confirmation email
        tasks.send_registration_email_task.delay(order.id, order.billingEmail)

    elif flow in ('dealer', 'dealer_assistant'):
        # Dealer-specific: mark assistants paid, send dealer email
        # Lazy import to avoid circular: apps.py → dealers.py → models.py → apps.py
        from registration.views.dealers import _dealer_payment_success_actions
        _dealer_payment_success_actions(order, flow)

    elif flow == 'upgrade':
        # Upgrade-specific: send upgrade confirmation email via Celery
        first_item = order.orderitem_set.first()
        if first_item:
            tasks.send_upgrade_payment_email_task.delay(
                first_item.badge.attendee.id, order.id
            )
```

**Why lazy imports inside the function?** `apps.py` is loaded early in Django's startup sequence. If it imported `registration.views.dealers` at module level, that import would trigger `dealers.py` to import `models.py`, which might not be ready yet. Lazy imports (inside function body) defer resolution until the function is actually called, by which time all apps are fully initialized.

**Why is `notify_terminal` not called from the signal?** `notify_terminal` in `ordering.py` uses `request.COOKIES` to find the terminal token — it requires the HTTP request object. While the signal fires during an HTTP request (`process_data`), the signal protocol does not pass the request object. However, since `notify_terminal` is only relevant for onsite workflows (where a physical terminal is associated with the checkout), and onsite payments go through the `onsite` branch (which returns success immediately, not through PayPal), this is not a problem.

**Why is `add_attendee_to_assistant` not called from the signal?** Same reason — it reads `request.session.get("assistant_id")`. This is handled in the `checkout` view before the PayPal redirect (see Step 4).

---

## Step 3: Refactor `do_checkout` — `registration/views/ordering.py`

### What changed and why

**Signature change:** The function previously had `paypal_order_id` as its first argument (added during an earlier migration attempt). However, both `dealers.py` (lines 323, 486) and `upgrade.py` (line 216) call `do_checkout` with only 7 positional arguments — the old signature before `paypal_order_id` was added. This means those callers currently pass `billing_data` as `paypal_order_id`, causing a `TypeError` when `do_checkout` tries to call `capture_paypal_payment(paypal_order_id, order)` with billing data as the order ID.

The fix: remove `paypal_order_id` entirely. The new signature matches what `dealers.py` and `upgrade.py` already use:

```python
@transaction.atomic
def do_checkout(
    billing_data,       # dict: cc_firstname, cc_lastname, email, address1, etc.
    total,              # Decimal: total amount to charge
    discount,           # Discount model instance or None
    cart_items,         # list[Cart]: new attendee cart items (from session)
    order_items,        # list[OrderItem]: existing order items (upgrades/dealers)
    donation_org,       # Decimal: donation to the organization
    donation_charity,   # Decimal: donation to charity
    request=None,       # HttpRequest (optional, not currently used inside function)
    flow='registration', # str: 'registration'|'dealer'|'dealer_assistant'|'upgrade'
):
```

**Why `@transaction.atomic`?** `do_checkout` performs multiple sequential database writes: saving the Order, creating OrderItems, creating the Payment. If Payment creation fails (e.g., invalid variant configuration), the transaction rolls back the Order and OrderItems, preventing orphaned records.

**Return value change:** Previously returned `(success: bool, message: dict|str, order: Order)`. Now returns `(success: bool, message: dict|str, order: Order|None, redirect_url: str|None)`. The 4-tuple allows callers to get the payment redirect URL without having to know about `Payment` models or `reverse()`.

**What `do_checkout` now does (the core logic):**

1. Creates and validates `OrderForm` with billing address data. The `OrderForm` enforces required fields (email, billing name) based on the event's `collectBillingAddress` setting. On failure, returns early with form error details.

2. Saves the `Order` with `status=PENDING` (not COMPLETED). The order exists in the database but is not yet paid. This is necessary because the django-payments `Payment` needs a real database `Order` to link to via the FK, and `get_purchased_items()` (called by django-payments during PayPal redirect) needs to read the order's reference.

3. Attaches cart/order items. For `cart_items` (new Cart model instances from the session), calls `cart.saveCart(item)` to convert them into `OrderItem` records and links them to the order. For `order_items` (existing `OrderItem` instances for upgrades/dealer payments), simply sets `order_item.order = order` and saves.

4. Creates the `Payment` via `get_payment_model().objects.create(...)`. Key fields:
   - `variant='paypal'` — selects the PayPal backend from `PAYMENT_VARIANTS` in settings
   - `total`, `currency` — must match exactly what will be charged
   - `billing_*` fields — passed to PayPal for display on the checkout page
   - `extra_data=json.dumps({'flow': flow})` — persists the flow type for the signal handler
   - `order=order` — the FK link

5. Returns `redirect_url = reverse('registration:payment_details', ...)`. The caller returns this URL to the frontend JS, which then navigates the browser to it.

**Why is `discount.used` incremented here (before payment confirmation)?**

In the old flow, discount counting happened after successful payment capture. In the new flow, the user is redirected to PayPal after the Order is created. If we waited until payment confirmation to increment, there would be a window where two users could both try to use the same single-use discount simultaneously. Incrementing in `do_checkout` (when the Order is created) prevents this race condition. The downside is that a user who abandons PayPal "uses up" a discount slot. The `expire_stale_payments` management command (see "Abandoned Payment Handling" above) reclaims these slots when it marks stale orders as Failed.

**New imports needed in `ordering.py`:**
```python
from django.db import transaction        # for @transaction.atomic on do_checkout
from django.urls import reverse          # for generating payment_details URL
from django.conf import settings         # for settings.PAYPAL_CURRENCY
```

**Imports to remove from `ordering.py`:**
```python
# Remove: these functions are being deleted from registration/payments.py
from registration.payments import (
    TranslatedCartItem,
    capture_paypal_payment,
    create_unpaid_paypal_order,
)
# Remove: duplicate import (same symbols imported twice, keep only line 11)
from payments import get_payment_model, RedirectNeeded   # line 13 — remove
# Remove: PayPal SDK exception no longer needed
from paypalserversdk.exceptions.api_exception import ApiException  # line 12 — remove
```

**Delete the `create_paypal_order` function (lines 288–401 of `ordering.py`):**

This function was the first endpoint in the old PayPal JS SDK flow. It constructed `TranslatedCartItem` objects and called `create_unpaid_paypal_order()` from `registration/payments.py`. Since both that file and its imports are being deleted, leaving this function would cause `NameError` at import time. The function is dead code in the new flow — `do_checkout` now creates the `Payment` directly, and django-payments creates the PayPal order internally when `get_form()` is called. Delete the entire function including its `@idempotency_key` decorator.

---

## Step 4: Rewrite `checkout` view — `registration/views/ordering.py`

### What changed and why

The `checkout` view handles three distinct payment scenarios. Only the PayPal scenario changes; zero-total and onsite are preserved exactly.

**Bug 1 fixed — `orderID` check removed:**
```python
# BEFORE (broken — this check rejects all requests now that orderID is not sent):
if not "orderID" in post_data:
    return common.abort(400, "Missing PayPal order ID")
```
The `orderID` was the PayPal order ID created by the now-deleted `create_paypal_order` endpoint. Removing this check is safe because the PayPal branch now creates its own `Payment` (which internally creates the PayPal order).

**Bug 2 fixed — `pbill` moved after zero-total check:**
```python
# BEFORE (line 450, KeyError for zero-total — JS sends empty POST body {}):
pbill = post_data["billingData"]

# AFTER: access billing data only when actually needed
if subtotal == 0:
    ... # zero-total path, no billing data needed
    return common.success()

pbill = post_data.get("billingData", {})  # safe default
```

**Onsite branch — unchanged behavior:**
The onsite branch creates an `Order` with `billingType=UNPAID` and status `"Onsite Pending"`. These orders are picked up by the physical registration terminal software. No payment is processed online; the terminal handles it separately. This path is unchanged except the shared `if status:` block is no longer shared — onsite now has its own explicit `return common.success()`.

**PayPal branch — new behavior:**
```python
status, message, order, redirect_url = do_checkout(
    pbill, total, discount, cart_items, order_items, porg, pcharity, request
)
if status:
    # add_attendee_to_assistant uses session data (assistant_id) which must be
    # read before clear_session() deletes it. It links a dealer assistant's
    # DealerAsst record to the newly registered attendee.
    existing_order_item = order.orderitem_set.first()
    if existing_order_item:
        add_attendee_to_assistant(request, existing_order_item.badge.attendee)

    # Delete Cart model instances (temporary shopping cart records) from the DB.
    # These must be deleted NOW (before the PayPal redirect) because after
    # clear_session(), session_items is gone and we can't retrieve them later.
    Cart.objects.filter(id__in=session_items).delete()
    common.clear_session(request)

    # Return the payment URL to the frontend JS for redirect
    return common.success(reason={'redirect_url': redirect_url})
else:
    return common.abort(400, message)
```

**Why not send the registration email here?** Sending the email from `checkout` was appropriate when payment was captured synchronously (old SDK flow). Now the user is redirected to PayPal, and payment confirmation happens in `process_data()` when the user returns. Sending the email here would mean the user gets a confirmation email before they have even approved the payment on PayPal — the payment might still be cancelled. Email is now sent from the `status_changed` signal handler after PayPal confirms payment.

**Why not call `notify_terminal` here?** The order is `PENDING`, not `COMPLETED`, so notifying the terminal that registration is complete would be premature. `notify_terminal` requires the HTTP request object (for `request.COOKIES`), and the signal handler doesn't have access to it. Since `notify_terminal` is only relevant for onsite workflows (which go through the onsite branch, not PayPal), this is not a problem.

---

## Step 5: Add `payment_success` and `payment_failed` views — `registration/views/ordering.py`

### What and why

These views are the landing pages after PayPal's redirect. They are **navigation-only** — they redirect the user to the appropriate "done" page for their flow type. They do NOT update the Order status (that is the signal's responsibility).

```python
def payment_success(request, payment_id):
    """
    Navigation view called by PayPal redirect after user approves payment.

    Security note: Does NOT mark the order as complete. Order completion
    happens via the payments.signals.status_changed signal triggered by
    django-payments' process_data() after verifying payment with PayPal's
    REST API. This prevents replay attacks where an attacker directly GETs
    this URL to fraudulently complete an order.
    """
    payment = get_object_or_404(get_payment_model(), id=payment_id)
    flow = json.loads(payment.extra_data or '{}').get('flow', 'registration')
    done_map = {
        'dealer': 'registration:done_dealer',
        'dealer_assistant': 'registration:done_dealer',
        'upgrade': 'registration:done_upgrade',
    }
    return redirect(reverse(done_map.get(flow, 'registration:done')))


def payment_failed(request, payment_id):
    """
    Navigation view called by PayPal redirect after user cancels payment.

    Same security model as payment_success: order status is managed by
    the status_changed signal, not here.
    """
    payment = get_object_or_404(get_payment_model(), id=payment_id)
    flow = json.loads(payment.extra_data or '{}').get('flow', 'registration')
    done_map = {
        'dealer': 'registration:done_dealer',
        'dealer_assistant': 'registration:done_dealer',
        'upgrade': 'registration:done_upgrade',
    }
    return redirect(reverse(done_map.get(flow, 'registration:done')))
```

**Why does `payment_failed` look identical to `payment_success`?** Because both just navigate to the done page. The "done" page content (success vs. failure message) is determined by the Order's status at the time the page renders. By the time the user's browser reaches either of these views, `process_data()` has already executed the payment (or rejected it), fired the signal, and updated the Order status — all synchronously within the preceding redirect. The done page reads the current Order status from the database and displays the appropriate message.

**`payment_details` already exists** (lines 574–585 of `ordering.py`) — it was added in the initial migration stub. This view calls `payment.get_form()`, which raises `RedirectNeeded` with the PayPal URL, triggering a server-side redirect. No changes needed to this function; only URL wiring (Step 8) is needed.

---

## Step 6: Update `dealers.py` — `registration/views/dealers.py`

### What changed and why

Two functions in `dealers.py` call `do_checkout`. Both need to use the new 4-tuple return value and pass the `flow` parameter.

**`add_assistants_checkout`** — for adding dealer assistants (table partners). Uses `flow='dealer_assistant'` so the signal handler knows to send assistant-specific emails.

Current broken call (wrong arg count):
```python
status, message, order = do_checkout(billing_data, total, None, [], [order_item], 0, 0)
```
Fixed call:
```python
status, message, order, redirect_url = do_checkout(
    billing_data, total, None, [], [order_item], 0, 0, flow='dealer_assistant'
)
if status:
    # The signal handler will mark assistants as paid and send emails after payment confirmation.
    # No cart to delete; no session to clear (done by signal handler via clear_session).
    return common.success(reason={'redirect_url': redirect_url})
else:
    return common.abort(500, message)
```

The success block that previously marked assistants as paid and sent emails:
```python
# BEFORE (to be removed):
if status:
    for assistant in dealer.dealerasst_set.all().filter(paid=False):
        assistant.paid = True
        assistant.save()
    clear_session(request)
    registration.emails.send_dealer_assistant_email(dealer.id)
    ...
```
This logic moves to `_dealer_payment_success_actions` (called from the signal handler) because it must only run after payment confirmation.

**`checkout_dealer`** — for paying the main dealer table fee. Uses `flow='dealer'`.

Current broken call:
```python
status, message, order = do_checkout(pbill, total, discount, None, order_items, porg, pcharity)
```
Fixed call:
```python
status, message, order, redirect_url = do_checkout(
    pbill, total, discount, None, order_items, porg, pcharity, flow='dealer'
)
```

Note: `cart_items=None` (not `[]`). In `do_checkout`, `if cart_items:` evaluates `None` as falsy, so execution falls through to `elif order_items:`. ✓

**Important:** The failure path in `checkout_dealer` currently calls `order.delete()`. Since `do_checkout` returns `order=None` when form validation fails, this must be guarded:
```python
else:
    if order:
        order.delete()
    return common.abort(400, message)
```

**`_dealer_payment_success_actions` helper** — new function called by the signal handler:

```python
def _dealer_payment_success_actions(order, flow):
    """
    Post-payment actions for dealer flows. Called from apps.py signal handler.

    Finds the Dealer whose attendee matches the order's first badge, then:
    - For 'dealer' flow: marks ALL assistants paid, resets token, sends payment email
    - For 'dealer_assistant' flow: marks only unpaid assistants, sends assistant emails

    All email sending uses Celery async tasks because this runs inside
    process_data(), which is an HTTP request handler.
    """
    from registration import tasks

    try:
        # The order was created in do_checkout with dealer's OrderItems, each of which
        # links to a Badge, which links to an Attendee, which is the Dealer's attendee.
        dealer = Dealer.objects.get(attendee=order.orderitem_set.first().badge.attendee)
    except (Dealer.DoesNotExist, AttributeError):
        return  # Defensive: order might not have items or badge

    if flow == 'dealer':
        # Mark ALL assistants as paid (not just unpaid — this is a full table payment)
        for asst in dealer.dealerasst_set.all():
            asst.paid = True
            asst.save()
        # resetToken() invalidates the dealer's registration link (security best practice)
        dealer.resetToken()
        tasks.send_dealer_payment_email_task.delay(dealer.id, order.id)

    elif flow == 'dealer_assistant':
        # Only mark previously-unpaid assistants (don't overwrite already-paid ones)
        for asst in dealer.dealerasst_set.filter(paid=False):
            asst.paid = True
            asst.save()
        # Send confirmation to dealer via Celery
        tasks.send_dealer_assistant_email_task.delay(dealer.id)
        # Send registration invite to new assistants who haven't registered yet
        for asst in dealer.dealerasst_set.filter(attendee__isnull=True):
            tasks.send_dealer_assistant_registration_invite_task.delay(asst.id)
```

---

## Step 7: Update `upgrade.py` — `registration/views/upgrade.py`

### What changed and why

`checkout_upgrade` calls `do_checkout` with the old 7-arg signature and unpacks a 3-tuple. Fix to 4-tuple and add `flow='upgrade'`:

```python
# BEFORE (wrong unpacking):
status, message, order = do_checkout(pbill, total, None, [], order_items, porg, pcharity)
if status:
    return send_upgrade_email(request, attendee, order)
else:
    order.delete()
    return common.abort(400, message)

# AFTER:
status, message, order, redirect_url = do_checkout(
    pbill, total, None, [], order_items, porg, pcharity, flow='upgrade'
)
if status:
    return common.success(reason={'redirect_url': redirect_url})
else:
    if order:
        order.delete()   # Clean up the partially-created order on failure
    return common.abort(400, message)
```

The `send_upgrade_email` call moves to the signal handler in `apps.py`. The email is sent after PayPal confirms payment (via the `process_data` REST API verification), not immediately.

**Why `order.delete()` on failure?** Unlike the main checkout where cart items are re-usable (user can try again), in the upgrade flow the `OrderItem` records were pre-created and linked. On failure, `do_checkout` has already saved the Order and linked OrderItems. Deleting the failed Order cascades to remove those partial OrderItems, keeping the database clean. The original code had this too.

**Why `if order:`?** `do_checkout` returns `order=None` when form validation fails (the Order is never created). Calling `.delete()` on `None` raises `AttributeError`. The guard handles both failure cases: form validation failure (`order=None`) and payment setup failure (`order` exists but needs cleanup).

---

## Step 8: Wire URLs — `registration/urls.py`

### What and why

Add three URL patterns to expose the new views. These go under the `registration` namespace (set at the top of `registration/urls.py`), which is why the `reverse()` calls in Step 1 use `'registration:payment_details'` etc.

```python
path(
    'payment/<int:payment_id>/',
    registration.views.ordering.payment_details,
    name='payment_details',
),
path(
    'payment/<int:payment_id>/success/',
    registration.views.ordering.payment_success,
    name='payment_success',
),
path(
    'payment/<int:payment_id>/failed/',
    registration.views.ordering.payment_failed,
    name='payment_failed',
),
```

These use `<int:payment_id>` (integer capture) rather than UUIDs. The `Payment.pk` is a database auto-increment integer, not a UUID — `<int:>` is the correct converter. While an integer ID is technically guessable (sequential), the `payment_success`/`payment_failed` views don't perform any state changes, so there is no security risk in accessing them with a known ID. The actual security boundary is `process_data()`, which verifies payment by calling PayPal's REST API before updating any order status.

The `payment_details` view is already implemented at `ordering.py:574–585`. Only the URL wiring was missing.

---

## Step 9: Fix settings — `fm_eventmanager/settings.py`

### Changes and rationale

**`PAYMENT_HOST` — make configurable via environment variable:**
```python
# Before:
PAYMENT_HOST = 'localhost:8000'

# After:
PAYMENT_HOST = os.getenv('PAYMENT_HOST', 'localhost:8000')
```
`PAYMENT_HOST` is used by django-payments to construct the absolute callback URL (`https://{PAYMENT_HOST}/payments/process/<token>/`) that PayPal redirects the user's browser to after they approve or cancel payment. In production, this **must** be the real publicly accessible hostname (e.g., `registration.furpocalypse.com`). If left as `localhost:8000`, users paying via PayPal will be redirected to `https://localhost:8000/...` — which will fail. Using an env var follows the same pattern as `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET`, etc. already in this file. `os` is already imported at line 13.

**`endpoint` — make configurable via environment variable:**
```python
# Before:
'endpoint': 'https://api.sandbox.paypal.com',

# After:
'endpoint': os.getenv('PAYPAL_ENDPOINT', 'https://api.sandbox.paypal.com'),
```
This allows switching between sandbox and production PayPal environments without code changes. Production value: `https://api.paypal.com`.

**`capture: True` — match old payment behavior:**
```python
# Before:
'capture': False,

# After:
'capture': True,
```
With `capture: False`, django-payments would only *authorize* the payment (hold the funds) without capturing them. A separate `payment.capture()` call would be needed later. The old PayPal SDK code used `CheckoutPaymentIntent.CAPTURE` — immediate capture. Setting `capture: True` means django-payments captures the payment automatically when the user approves it on PayPal, matching the previous behavior.

### Update `settings.py.devel`

`fm_eventmanager/settings.py.devel` needs the same payment settings. It currently lacks `PAYMENT_MODEL`, `PAYMENT_VARIANTS`, `PAYMENT_HOST`, and `PAYMENT_USES_SSL`. Add:

```python
PAYMENT_HOST = 'localhost:8000'
PAYMENT_USES_SSL = True
PAYMENT_MODEL = 'registration.models.Payment'
PAYMENT_VARIANTS = {
    'paypal': (
        'payments.paypal.PaypalProvider',
        {
            'client_id': PAYPAL_CLIENT_ID,
            'secret': PAYPAL_CLIENT_SECRET,
            'endpoint': 'https://api.sandbox.paypal.com',
            'capture': True,
        }
    )
}
```

Also remove `'registration.context_processors.square_environment'` from `TEMPLATES[0]['OPTIONS']['context_processors']` (line 127) — the context processor file is being deleted and leaving this reference will cause `ImportError` on startup.

### Update `settings.py.direnv`

Remove `'registration.context_processors.square_environment'` from `TEMPLATES[0]['OPTIONS']['context_processors']` (line 129). Add the `PAYMENT_*` settings block to match `settings.py`.

### Update `example.env`

Add PayPal and payment host configuration:
```
# Payment processing (django-payments + PayPal)
PAYMENT_HOST=your-domain.com
PAYPAL_CLIENT_ID=your-client-id
PAYPAL_CLIENT_SECRET=your-secret
PAYPAL_ENDPOINT=https://api.sandbox.paypal.com
```

Mark Square entries as deprecated (Zettle replacement pending):
```
# Square (DEPRECATED — being replaced by Zettle)
# SQUARE_APPLICATION_ID=sandbox-sq0i-.....
# ...
```

---

## Step 10: Replace `payments-paypal.js`

### What and why

The old file used PayPal's JavaScript SDK (loaded via a `<script>` tag from PayPal's CDN) to render PayPal Buttons and handle the two-round-trip flow (create order → approve → capture). This approach is incompatible with the new server-side redirect flow.

The new file is a standalone JavaScript module (no external SDK dependency) that:
1. On page load, finds `#card-container` and injects a "Pay with PayPal" button
2. On button click, collects billing form fields and POSTs to `URL_REGISTRATION_CHECKOUT`
3. On success response (containing `redirect_url`), navigates the browser to that URL
4. On error, displays an alert using `showAlert()` (defined in `checkout.js`)

```javascript
document.addEventListener('DOMContentLoaded', function () {
    const container = document.getElementById('card-container');
    if (!container) return;  // Guard: page might not have a payment container

    // Inject the Pay button into the container div
    container.innerHTML = '<button class="btn btn-primary" id="paypal-checkout-button">Pay with PayPal</button>';

    document.getElementById('paypal-checkout-button').addEventListener('click', async function (e) {
        e.preventDefault();
        this.disabled = true;       // Prevent double-submit
        if (typeof hideAlert === 'function') hideAlert();

        const body = JSON.stringify({
            onsite: false,          // Always false for online checkout
            billingData: {
                // Field IDs match the billing form in checkout.html, dealer-checkout.html,
                // and upgrade-checkout.html. Optional chaining (?.) handles cases where
                // collectBillingAddress is false and these fields don't exist in the DOM.
                cc_firstname: document.getElementById('fname')?.value || '',
                cc_lastname:  document.getElementById('lname')?.value || '',
                email:        document.getElementById('email')?.value || '',
                address1:     document.getElementById('add1')?.value || '',
                address2:     document.getElementById('add2')?.value || '',
                city:         document.getElementById('city')?.value || '',
                state:        document.getElementById('state')?.value || '',
                country:      document.getElementById('country')?.value || '',
                postal:       document.getElementById('postal')?.value || '',
            },
            charityDonation: document.getElementById('donateCharity')?.value || '0',
            orgDonation:     document.getElementById('donateOrg')?.value || '0',
        });

        try {
            // postJSON and formatError are defined in checkout.js (loaded first)
            // URL_REGISTRATION_CHECKOUT is set as a JS const in each template's <script> block
            const response = await postJSON(URL_REGISTRATION_CHECKOUT, body);
            if (response.ok) {
                const data = await response.json();
                if (data.success && data.reason?.redirect_url) {
                    // Navigate to the payment_details view, which will redirect to PayPal
                    window.location.href = data.reason.redirect_url;
                    return;
                }
            }
            const reason = await formatError(response);
            if (typeof showAlert === 'function') showAlert(`<b>Payment error:</b> ${reason}`);
            else alert(`Payment error: ${reason}`);
        } catch (err) {
            if (typeof showAlert === 'function') showAlert(`<b>Payment error:</b> ${err}`);
            else alert(`Payment error: ${err}`);
        }
        this.disabled = false;  // Re-enable on error so user can retry
    });
});
```

This file replaces **both** the old `payments-paypal.js` (attendee checkout) **and** the missing `payments.js` (dealer/upgrade checkouts), which is why the dealer/upgrade templates will reference this same file.

---

## Step 11: Update templates

### `checkout.html` changes

**Remove** the PayPal JS SDK `<script>` include block (lines 286–297). This CDN script (`https://www.paypal.com/sdk/js?...`) was needed for the PayPal Buttons component. Since we're using a server-side redirect, no client-side PayPal SDK is needed.

**Remove** `const URL_REGISTRATION_CREATEORDER = "{% url 'registration:paypalcreate' %}";` (line 304). This referenced the deleted `create_paypal_order` endpoint. Removing it also fixes the `NoReverseMatch` error that currently prevents the page from loading.

**Remove** `const APPLICATION_ID = "{% settings_value 'SQUARE_APPLICATION_ID' %}";` and `const LOCATION_ID = "{% settings_value 'SQUARE_LOCATION_ID' %}";` (lines 300–301). These were Square-specific constants that are no longer needed.

**Keep** `{% static 'js/payments-paypal.js' %}` — this now loads the new button-injection code.

**Keep** `URL_REGISTRATION_CHECKOUT` — this is still used by the new `payments-paypal.js` to submit billing data.

### `dealer-checkout.html` changes

**Remove** the conditional Square CDN include (`https://web.squarecdn.com/v1/square.js`). Square payment processing is removed.

**Replace** `{% static 'js/payments.js' %}` with `{% static 'js/payments-paypal.js' %}`. The missing `payments.js` was the old Square payments JavaScript. The new `payments-paypal.js` provides the equivalent functionality.

**Remove** `const APPLICATION_ID = ...` and `const LOCATION_ID = ...` — Square credentials no longer needed in the frontend.

### `upgrade-checkout.html` changes

Same as dealer-checkout: replace `payments.js` → `payments-paypal.js`, remove Square constants.

---

## Step 12: Strip Square code

### `registration/payments.py` — delete entirely

This file contains:
- All commented-out Square functions (`charge_square_payment`, `refresh_payment`, `refund_card_payment`, `create_square_order`, `prompt_terminal_payment`) — all return "Square support has been removed!" stubs
- `SQUARE_REQUESTS` Prometheus histogram — no longer needed
- `BillingData` TypeAlias — used only by the above functions, now removed
- `TranslatedCartItem` TypedDict — used only by the deleted `create_unpaid_paypal_order` function
- `create_unpaid_paypal_order` — the manual PayPal SDK function, replaced by django-payments
- `capture_paypal_payment` — the manual PayPal SDK capture function, replaced by django-payments
- All `paypalserversdk` imports
- The `PaypalServersdkClient` module-level client

Nothing in this file is needed after the migration.

### `registration/views/ordering.py` — delete `create_paypal_order` function

Delete the `create_paypal_order` function (lines 288–401). This was the first endpoint in the old PayPal JS SDK flow. It imports `TranslatedCartItem` and `create_unpaid_paypal_order` from `registration/payments.py` and `ApiException` from `paypalserversdk` ��� all of which are being deleted. Leaving this function would cause `NameError` at import time. The function is dead code in the new flow — `do_checkout` now creates the `Payment` directly, and django-payments creates the PayPal order internally when `get_form()` is called. Delete the entire function including its `@idempotency_key` decorator.

### `registration/context_processors.py` — delete entirely

This file only exports `square_environment(request)` which returns `{"SQUARE_ENVIRONMENT": settings.SQUARE_ENVIRONMENT}` to templates. Without Square, this context variable is meaningless. Templates that referenced it (checkout.html) will need to have those references removed — verify no template still uses `{{ SQUARE_ENVIRONMENT }}` after cleanup.

### `fm_eventmanager/settings.py` — remove Square config

Remove:
- Line 122: `'registration.context_processors.square_environment'` from `TEMPLATES[0]['OPTIONS']['context_processors']`. Without the context processor file, leaving this here would cause `ImportError` on startup.
- Lines 211–215: All `SQUARE_*` settings. These are placeholder/sandbox values in the defaults file; production values come from environment variables.
- Line 229: `REGISTER_SQUARE_LOCATION = SQUARE_LOCATION_ID`. This was used for associating Square locations; no longer needed.

### `registration/static/js/payments-square.js` — delete

The Square Web Payments SDK JavaScript wrapper. No longer needed.

---

## Step 12a: Update dependencies — `pyproject.toml`

### What and why

Remove SDK dependencies that are no longer used after the migration:

```toml
# Remove — all consuming code in registration/payments.py is deleted:
"paypal-server-sdk==2.2.0",

# Remove — all Square payment code is deleted/stubbed:
"squareup==44.0.1.20260122",
```

After removing these lines from `pyproject.toml`, regenerate the lockfile:

```bash
uv lock
```

This also reduces the project's dependency surface area and avoids pulling in transitive dependencies (e.g., PayPal SDK's `apimatic-core`, `jsonpickle`; Square SDK's `deprecation`, `jsonpickle`) that are no longer needed.

---

## Step 13: Replace `test_payments.py`

### Why delete the existing tests

`registration/tests/test_payments.py` tests `create_unpaid_paypal_order` and `orders_controller` from `registration.payments` — both of which are being deleted. The tests also import from `paypalserversdk` which will be removed from dependencies. Keeping the file would cause `ImportError` at test collection time.

The existing tests are integration tests that hit the live PayPal sandbox API. They require valid credentials and skip themselves if the sandbox is not configured. While valuable for verifying PayPal connectivity, they test the SDK layer that is being replaced, not the application logic.

### What new tests cover

New file: `registration/tests/test_payment_flow.py`

Uses `@override_settings(PAYMENT_VARIANTS={'paypal': ('payments.dummy.DummyProvider', {})})` to replace the real PayPal backend with `DummyProvider` — a testing backend bundled with django-payments that:
- Accepts or rejects payments without contacting any external service
- Fires the `status_changed` signal properly when `payment.change_status()` is called
- Raises `RedirectNeeded` to simulate the PayPal redirect

This lets tests run in CI without PayPal sandbox credentials.

**Test: `DoCheckoutTestCase.test_do_checkout_creates_pending_order_and_payment`**
Verifies that calling `do_checkout` with valid billing data:
- Returns `(True, ..., order, redirect_url)` 4-tuple
- Creates an `Order` with `status = PENDING`
- Creates a `Payment` linked to the Order with correct total and currency
- Returns a `redirect_url` pointing to `/registration/payment/<id>/`

**Test: `DoCheckoutTestCase.test_do_checkout_invalid_form_returns_failure`**
Verifies that empty billing data causes form validation failure and returns `(False, ..., None, None)`.

**Test: `PaymentSignalTestCase.test_status_confirmed_completes_order`**
Creates a PENDING order via `do_checkout`, then calls `payment.change_status(PaymentStatus.CONFIRMED)` (simulating what django-payments does when it verifies the payment via PayPal's REST API). Verifies:
- `order.status` changes to `COMPLETED`
- `tasks.send_registration_email_task.delay()` is called with the correct arguments

**Test: `PaymentSignalTestCase.test_status_rejected_fails_order`**
Same setup, but calls `payment.change_status(PaymentStatus.REJECTED)`. Verifies `order.status` changes to `FAILED`.

**Test: `PaymentSignalTestCase.test_signal_idempotent_no_double_update`**
Creates a PENDING order, confirms it via signal, then fires the signal again. Verifies:
- Order status remains `COMPLETED` (no error)
- Email task is only called once (the second signal is a no-op because the guard `order.status == 'Pending'` fails)

**Test: `ZeroCheckoutTestCase.test_zero_checkout_still_works`**
Regression test: creates a cart with a zero-total item, calls `doZeroCheckout`. Verifies the order is created with `status='Complete'` and `billingType=COMP`. Ensures the zero-total path was not accidentally broken by the PayPal migration.

**Test: `PaymentViewTestCase.test_payment_success_redirects_to_done`**
Creates a Payment with `extra_data='{"flow": "registration"}'`, GETs `/registration/payment/<id>/success/`. Verifies response is a 302 redirect to `registration:done`.

**Test: `PaymentViewTestCase.test_payment_failed_redirects_to_done`**
Same setup, GETs `/registration/payment/<id>/failed/`. Verifies redirect to `registration:done`.

**Test: `PaymentViewTestCase.test_payment_details_redirects`**
Creates a Payment, GETs `/registration/payment/<id>/`. Verifies either a 302 redirect (from `RedirectNeeded`) or a 200 with the payment form (depending on `DummyProvider` behavior).

**Test: `PaymentViewTestCase.test_invalid_payment_id_returns_404`**
GETs `/registration/payment/99999/success/`. Verifies 404 response.

**Test: `DealerPaymentActionsTestCase.test_dealer_payment_success_actions`**
Creates an Order with a Dealer's OrderItem and calls `_dealer_payment_success_actions(order, 'dealer')`. Verifies:
- All dealer assistants are marked as paid
- `dealer.resetToken()` was called
- `tasks.send_dealer_payment_email_task.delay()` was called

**Test: `UpgradeFailureTestCase.test_upgrade_checkout_failure_cleans_up_order`**
Calls `do_checkout` with invalid billing data for the upgrade flow. Verifies that when `order=None` is returned, the `if order: order.delete()` guard prevents `AttributeError`.

**Test: `ExpireStalePaymentsTestCase.test_expire_stale_payments_command`**
Creates a Payment with `status=WAITING` and `created` timestamp 3 hours ago. Runs the `expire_stale_payments` management command. Verifies:
- Payment status changes to `REJECTED`
- Associated Order status changes to `Failed`
- Discount slot is reclaimed (if applicable)

The tests require a test fixture that provides the `Event` database object that `do_checkout` queries via `Event.objects.get(default=True)`. This fixture already exists in `registration/tests/common.py` (`DEFAULT_EVENT_ARGS`).

---

## Step 14: Generate DB migration

After modifying `registration/models.py` to add the `order` ForeignKey to `Payment`:

```bash
python manage.py makemigrations registration --name payment_order_fk
```

This generates a migration that adds the `order_id` column (nullable FK to `registration_order`) to the `registration_payment` table. The table is created by django-payments when you run `python manage.py migrate` after adding `'payments'` to `INSTALLED_APPS` — this was already done. The migration only adds our new FK column.

Run `python manage.py migrate` after generating the migration to apply it.

---

## Step 15: Update documentation

### `README.md`

The README currently references Square in multiple places. Update:

- **Line 17:** Change "Take payments for pre-registration using Square, both online and in-person" to "Take payments for pre-registration using PayPal (via django-payments), both online and in-person"
- **Lines 42 and 65:** Change "You'll need a Square developer account to take payments: https://squareup.com/signup..." to "You'll need a PayPal developer account to take payments: https://developer.paypal.com/dashboard/applications/"
- **Line 127:** Change "configure the database, mail server, Square, etc" to "configure the database, mail server, PayPal, etc"
- **Line 173:** Update the on-site payments reference to note that Zettle will replace Square terminals (future work)
- **Lines 182–184:** Update or remove the `[square]` link reference at the bottom

### Docstrings

Add or update docstrings on all new/modified functions:
- `do_checkout()` — document the new signature, return tuple, and flow parameter
- `payment_success()` — document that this is navigation-only (no state changes)
- `payment_failed()` — same as above
- `_dispatch_payment_success()` — document Celery task dispatch logic
- `_dealer_payment_success_actions()` — document dealer/assistant email logic
- `on_payment_status_changed()` — document idempotency guard and flow dispatch

---

## Known Limitations

1. **PayPal v1 REST API:** The django-payments PayPal provider uses `/v1/payments/payment` (legacy). PayPal has been promoting migration to the v2 Orders API and has officially deprecated the v1 Payments API. The v1 API is still functional as of 2026 but may eventually be sunset. Monitor PayPal's deprecation notices and consider upgrading django-payments or switching providers if v1 is removed. Additionally, the provider uses the legacy `api.sandbox.paypal.com` / `api.paypal.com` hostnames rather than PayPal's current `api-m.*` hostnames — both still work.

2. **No webhook fallback:** The django-payments PayPal provider is entirely redirect-based. If a user approves payment on PayPal but their browser never completes the redirect back (network failure, browser crash), the payment may have been executed on PayPal's side but our system will not know about it. The `expire_stale_payments` management command marks these as `REJECTED` on our side, but the funds may have been captured by PayPal. Manual reconciliation via the PayPal dashboard may be needed for disputed cases.

3. **Discount slot consumption timing:** Discount slots are consumed when the Order is created (before PayPal confirmation). A user who abandons the PayPal flow "uses up" a discount slot until the `expire_stale_payments` command reclaims it. During peak registration periods with limited-use discounts, this could temporarily block other users from using the same discount.

4. **Single line item on PayPal receipt:** PayPal's checkout page shows a single line item ("Registration Order ABC123") rather than per-attendee detail. This is a deliberate simplification to avoid circular imports between `models.py` and `views/ordering.py` (see Step 1 explanation).

5. **`payments/process/<token>/` must be publicly accessible:** PayPal redirects the user's browser to this URL after payment. If the application is behind a firewall or VPN that blocks external access, users will not be able to complete payment. Ensure firewall/proxy rules allow access to the `/payments/` URL path from the public internet.

---

## Critical Files Summary

| File | Change | Why |
|------|--------|-----|
| [registration/models.py](registration/models.py) | Add `order` FK + implement Payment methods; add `reverse`/`json` imports | Link Payment to Order; implement required BasePayment interface |
| [registration/apps.py](registration/apps.py) | Add `ready()` + `status_changed` signal handler + `_dispatch_payment_success` | Secure order completion via server-side API verification |
| [registration/views/ordering.py](registration/views/ordering.py) | Refactor `do_checkout` (7-arg, 4-tuple); rewrite `checkout`; add nav views; delete `create_paypal_order`; new imports; remove SDK imports | Fix broken signature, replace SDK with django-payments, separate nav from business logic |
| [registration/views/dealers.py](registration/views/dealers.py) | Update `do_checkout` calls with `flow=`; add `_dealer_payment_success_actions` | Fix broken calls, move post-payment logic to signal handler |
| [registration/views/upgrade.py](registration/views/upgrade.py) | Update `do_checkout` call with `flow='upgrade'` | Fix broken call |
| [registration/urls.py](registration/urls.py) | Add 3 payment URL patterns | Expose the new views |
| [fm_eventmanager/settings.py](fm_eventmanager/settings.py) | `PAYMENT_HOST` env var; `capture: True`; remove Square config | Production-ready config; match old capture behavior |
| [registration/static/js/payments-paypal.js](registration/static/js/payments-paypal.js) | Full rewrite (server-redirect flow) | Replace broken SDK-based flow |
| [registration/templates/registration/checkout.html](registration/templates/registration/checkout.html) | Remove PayPal SDK `<script>`; remove broken JS constants | Fix `NoReverseMatch`; remove dead code |
| [registration/templates/registration/dealer/dealer-checkout.html](registration/templates/registration/dealer/dealer-checkout.html) | `payments.js` → `payments-paypal.js`; remove Square CDN | Fix missing JS file |
| [registration/templates/registration/upgrade-checkout.html](registration/templates/registration/upgrade-checkout.html) | `payments.js` → `payments-paypal.js`; remove Square constants | Fix missing JS file |
| [registration/payments.py](registration/payments.py) | **Delete** | All content is deleted SDK code or Square stubs |
| [registration/context_processors.py](registration/context_processors.py) | **Delete** | Only contained Square context variable |
| [registration/static/js/payments-square.js](registration/static/js/payments-square.js) | **Delete** | Square payment SDK wrapper, no longer used |
| [registration/tests/test_payments.py](registration/tests/test_payments.py) | **Delete** | Tests functions being deleted |
| [registration/tests/test_payment_flow.py](registration/tests/test_payment_flow.py) | **Create** | Tests new do_checkout, signal handler, views, and management command |
| [registration/management/commands/expire_stale_payments.py](registration/management/commands/expire_stale_payments.py) | **Create** | Cleanup for abandoned PayPal payment flows |
| [pyproject.toml](pyproject.toml) | Remove `paypal-server-sdk`, `squareup` | Delete unused SDK dependencies |
| [example.env](example.env) | Add `PAYMENT_HOST`, PayPal vars; deprecate Square vars | Production deployment configuration |
| [fm_eventmanager/settings.py.devel](fm_eventmanager/settings.py.devel) | Add `PAYMENT_*` settings; remove Square context processor | Development settings parity |
| [fm_eventmanager/settings.py.direnv](fm_eventmanager/settings.py.direnv) | Add `PAYMENT_*` settings; remove Square context processor | direnv settings parity |
| [README.md](README.md) | Replace Square references with PayPal/django-payments | Accurate project documentation |

---

## Verification Steps

1. **Check no pending migrations:** `python manage.py makemigrations --check` should report "No changes detected" after running `--name payment_order_fk`.

2. **Run new tests:** `python manage.py test registration.tests.test_payment_flow` — verifies core payment logic without PayPal credentials.

3. **Run full test suite:** `python manage.py test registration` — ensures no regressions in existing tests (dealer, upgrade, webhook, etc.).

4. **Settings sanity check:** `python manage.py check` — should pass without `ImportError` from deleted context processor. Run this with **each** settings file variant (`settings.py`, `settings.py.devel`, `settings.py.direnv`) to verify none reference the deleted `square_environment` context processor.

5. **Check checkout page loads:** Load `/registration/cart/checkout/` in a browser — should render without `NoReverseMatch` error.

6. **End-to-end attendee flow (sandbox):** Add an item to cart → checkout → submit billing form → verify browser redirects to `/registration/payment/<id>/` → verify redirect to PayPal sandbox → approve → verify Order status becomes `Completed` and email is queued → verify browser lands on `/registration/cart/done/`.

7. **End-to-end cancel flow:** Same as above but cancel on PayPal → verify Order status becomes `Failed` → verify browser lands on done page.

8. **Verify PAYMENT_HOST produces correct redirect URLs:** In the sandbox, after clicking "Pay with PayPal", check the browser's network tab. The redirect from `payment_details` should go to `https://www.sandbox.paypal.com/...` with a `return_url` parameter containing `https://{PAYMENT_HOST}/payments/process/<token>/`. Verify `PAYMENT_HOST` is your actual domain, not `localhost:8000`.

9. **Dealer/upgrade checkout pages:** Navigate to dealer payment page and upgrade checkout page — verify both load without 404 (no missing `payments.js`) and render the "Pay with PayPal" button.

10. **Square constant cleanup:** Search templates for `SQUARE_ENVIRONMENT` — should return no matches (this would otherwise cause a Django template `VariableDoesNotExist` since the context processor is deleted).

11. **Stale payment cleanup:** Run `python manage.py expire_stale_payments --dry-run` — should execute without errors. If there are any WAITING payments in the database from testing, verify the command correctly identifies them.

12. **Dependency check:** Run `uv lock --check` to verify the lockfile is in sync with `pyproject.toml` after removing `paypal-server-sdk` and `squareup`.
