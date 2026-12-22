# What each kind of change needs

Call `propose` with `kind`, `why`, a new `key`, and the fields below. The
customer confirms each one with their passkey at the `link`.

| kind | also needs | may have |
| --- | --- | --- |
| `payment` | `bill`, or `to` and `amount` | `from`, `as`, `speed` |
| `payee` | `name` | `category` |
| `set_aside` | `name`, `amount` | |
| `budget` | `category`, `amount` | |
| `goal` | `name`, `amount`, `by`, `each_time`, `every` | |
| `rule` | `rule` | |
| `stop_charges` | `company_id` | `only_above` |
| `return_charge` | `transaction_id`, `problem` | `repeats` |
| `profile` | `field` | `amount` |
| `category` | `transaction_id`, `category` | |
| `more_authority` | `action`, `level` | |
| `top_up` | `amount` | |

- `why` is the customer's own words for `set_aside`, `budget`, `rule` and
  `profile`. For the rest it is your reason, which the customer reads.
- `payment` is for one you are unsure they want, or one outside your limits.
- `goal`: `amount` is the target, `by` the date, and `each_time` moves in every
  `week` or `month`. If the customer already allowed it, it opens at once and
  `outcome` is `done`.
- `rule`: an object with `then` (`refuse`, `ask` or `cap`), and `max` or
  `above_usual_percent`. `category`, `payee` and `action` narrow it. Try it
  first: `check` with the same `rule` shows what it would have done over the
  last 90 days.
- `return_charge`: `problem` is `duplicate` or `unauthorized`. A duplicate also
  needs `repeats`, the earlier transaction.
- `profile`: a `buffer` also needs `amount`.
- `stop_charges` does not cancel the service. Offer to draft the cancellation
  with `message_customer`.

If something is missing, the answer names it. Fix it and call again.
