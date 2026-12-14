# Cademy for Claude and ChatGPT

Cademy is the AI-native training management system for training providers: course booking, training management (TMS), learning management (LMS) and training CRM in one platform, used by 1,000+ training teams. This plugin connects Claude or ChatGPT to your Cademy account so you can run your whole training business from one conversation: build the course, sell the seats, run the day, teach, certify and invoice. It adds five skills that show the AI how a training admin does everyday jobs.

## What you can ask

- "Which courses are on this week, and does every date have a trainer?"
- "Run this week's first aid course day: everyone attended except Tom, issue certificates without emailing anyone, then ask for feedback."
- "Which bookings next week still owe money? Draft a reminder."
- "Set up a Fire Marshal refresher with two dates next month at our main venue, £95."
- "How did we do this month?"
- "Import these contacts and tell me about duplicates first."

## Skills

| Skill | What it does |
| --- | --- |
| `run-a-course-day` | Marks attendance, checks quizzes, issues certificates and requests feedback for one course date. |
| `chase-unpaid-bookings` | Lists bookings that still owe money for a period and drafts reminders, sending nothing until you say so. |
| `set-up-a-course` | Creates or copies a course with its price, dates, trainer and venue, and publishes it when you confirm. |
| `weekly-bookings-report` | Summarises dates, bookings, places, waitlists, money in and money owed for a period. Read only. |
| `import-from-a-spreadsheet` | Checks a spreadsheet row by row, reports duplicates and errors, then imports it once you confirm. |

## Getting started

1. You need a Cademy account. Anyone on the team can connect; what the AI can see and change follows that person's role in Cademy.
2. Install the Cademy plugin from the Claude or ChatGPT directory.
3. Connect when asked. A Cademy page opens where you sign in and approve the connection. You can disconnect at any time from Settings › Connected AI Apps in Cademy.

Set-up guide: <https://help.cademy.io/en/articles/18547504-set-up-cademy-mcp-in-chatgpt-claude-codex-and-other-ai-apps>

## What the Cademy server can do

The plugin connects to Cademy's AI app server, `https://mcp.cademy.io/mcp`. Besides reading your Cademy data, its tools can make these changes. Each one runs only for a signed-in Cademy user whose role allows it, and the AI shows a preview and asks you before any of them.

- **Send emails and messages:** send bulk emails to learners and contacts (`send_bulk_email`), reply to and start inbox conversations (`reply_to_conversation`, `start_conversation`), forward and resend emails (`forward_email`, `resend_email`), resend certificates and credit notes (`resend_certificate`, `resend_credit_note`), request feedback (`request_feedback`), and send the booking, order and certificate emails Cademy normally sends when bookings, orders and certificates are created or changed.
- **Publish:** make courses public or hidden (`set_course_visibility`), change which courses a collection shows (`change_collection_courses`), publish and reply to reviews (`publish_review`, `reply_to_review`).
- **Delete and cancel:** delete or archive records (`delete_record`), cancel orders, registrations, subscriptions and pay links (`cancel_order`, `cancel_registration`, `cancel_subscription`, `cancel_pay_link`), reject orders and decline booking requests (`reject_order`, `decline_booking_request`), and revoke certificates and awards (`revoke_certificate`, `revoke_awards`).
- **Take or record payments:** approve an order, which charges a card payment the customer authorised at checkout (`approve_order`), create pay links customers pay through (`create_pay_link`), issue invoices (`issue_invoice`), record payments and mark invoices paid (`record_order_payment`, `mark_invoice_paid`), and change gift card balances (`adjust_gift_card_balance`). The server never refunds: `prepare_refund` only gives a link where a Cademy System Admin confirms the refund in the Cademy app.
- **Change access:** add or cancel learner subscriptions and memberships (`add_subscription`, `cancel_subscription`), change organisation contacts' roles and remove people from organisations (`set_organisation_roles`, `remove_from_organisation`).

## Safety

- Every change goes through the same permission checks, plan limits and Activity Log as the Cademy app.
- Changes that send emails, move money or touch many records show a preview first, and the AI asks you before making them.
- The skills never send emails, publish courses or import data without your confirmation.

## Data and privacy

This plugin contains only instructions (skills) and the address of Cademy's AI app server, `https://mcp.cademy.io/mcp`. It runs no code on your computer, holds no secrets and fetches nothing else. When you use it, the AI app sends your requests to that server, which reads and changes your Cademy account on your behalf, using the access you approved. Cademy's privacy policy: <https://cademy.io/privacy>. Terms: <https://cademy.io/terms>.

## Support

Help centre: <https://help.cademy.io>. Issues with the plugin itself can be raised on this repository.

## Licence

MIT, see [LICENSE](LICENSE).
