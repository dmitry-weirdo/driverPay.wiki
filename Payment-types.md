## Типы платежных действий
| PaymentReasonType — dpopov |  PaymentType — Evgeniy | fromBalance  | toBalance  |
|---|---|---|---|---|
| JOB | REGULAR_JOB  | COMPANY | DRIVER  |
| - | CASH_JOB  |  DRIVER | COMPANY  |
| CREDIT | CREDIT   | COMPANY | DRIVER  |
| DEDUCTION | DEDUCTION | DRIVER | COMPANY |
| DEPOSIT | DEPOSIT  | DRIVER | DEPOSIT |
| RELEASE_DEPOSIT_TO_DRIVER | RELEASE_DEPOSIT | DEPOSIT | DRIVER |
| RELEASE_DEPOSIT_TO_COMPANY | TAKE_DEPOSIT  | DEPOSIT | COMPANY  |
| - | REFILL_DEPOSIT  | DEPOSIT | COMPANY |
| MANUAL_TRANSACTION  | - | DRIVER | COMPANY |

Вопросы:
* заводить ли отдельный тип для MT от компании драйверу (сейчас в UI вводится с минусом)
* нужен ли вообще тип REFILL_DEPOSIT — пополнение депозита от баланса компании?
