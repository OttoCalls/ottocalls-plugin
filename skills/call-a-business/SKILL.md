---
name: call-a-business
description: Use when the user wants a phone call made to a business on their behalf — booking a restaurant or appointment, cancelling a subscription or membership, disputing a charge, getting a refund, asking a question, or waiting on hold with an airline, the IRS or an insurer. Places the call with OttoCalls (make_call, get_call, answer_question).
---

# Call a business with OttoCalls

Otto is an AI that phones businesses for the user, and he opens every call by
saying he's an AI assistant calling for them and that the call is recorded. Each call has a fixed price
shown before paying, and the user is only charged if Otto gets it done.

## Before calling make_call
1. Pin down the business and its phone number. If the user didn't give a number,
   look it up and confirm it with them.
2. Get the task in one or two sentences: what Otto should achieve and any limits
   (times that work, the most they'll pay, whether to accept a retention offer).
3. Get the user's email (for the result) and their US or Canadian mobile
   (Otto calls it if the business asks something only the user knows).
4. Ask the user to confirm that they're the account holder (or authorized by them)
   and that the call is to a business. Only then send `authorized: true`.
   Never assume it on their behalf.

## Placing the call
- Call `make_call`. If it says details are missing, ask the user for exactly
  those and call it again. Don't invent details.
- The price comes from OttoCalls, never from you: quick calls are $5, customer-service calls $14,
  long-hold companies (airlines, IRS, insurers) $29.
- Show the user the payment link and price. Otto calls as soon as they pay.
  The link expires after 60 minutes.

## Following the call
- Check `get_call` about once a minute and tell the user the stage in a few words.
- If `get_call` shows a question from the business, ask the user and send the
  reply with `answer_question` right away. Otto waits about 2 minutes.
- When it's done, share the outcome and any confirmation number. If Otto
  couldn't do it, say why and that nothing was charged.
- If the business will call the user back instead (Otto books a callback when
  the wait is too long), tell the user to expect the call on their mobile, with
  any time or reference Otto got. Nothing was charged.
- If `get_call` says the payment link expired, nothing was charged and no call
  was made. Offer to order it again with `make_call`.

## Limits
Only calls to businesses. No private individuals, emergency services,
harassment, pranks, impersonation, or getting someone else's information.
Customers must have a US or Canadian mobile; Otto can call businesses in most countries.
