# Notification action (waiting for the endpoint)

Status: **not configured and not tested.** The sandbox API lists no notify path, so no tool points anywhere.

Once the instructor gives the URL and request format:

1. Add a Bolna custom function `send_confirmation` with that URL. Put any key in Bolna only.
2. Add this to the prompt, replacing the line that says you cannot send messages:

   > After rebook_flight or refund_booking succeeds, call send_confirmation once. Say it was sent only if the response says so. If it fails or times out, say the booking change is done but the confirmation could not be sent. Never call rebook_flight or refund_booking again because a notification failed.

3. Test: success, failure, and a timeout. Check the booking tool ran exactly once in each.
