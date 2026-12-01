# Changelog

All notable changes to `dashed-ecommerce-paynl` will be documented in this file.

## v4.10.2 - 2026-12-01

- De opties van de Pay.Parts-omgeving zijn vertaalbaar, met Engelse vertaling.

## v4.10.1 - 2026-12-01

- Ontbrekende vertaalsleutel toegevoegd voor de melding over een terugbetaling die nog niet te koppelen is.

## v4.10.0 - 2026-11-25

### Changed
- Meldingen over niet-gekoppelde terugbetalingen gaan naar de superadmins via de nieuwe vlag `is_superadmin` (vereist dashed-core ^4.124).

## v4.9.0 - 2026-11-18

### Added
- **Express-checkout voorbereid (Apple Pay in één stap vanaf de wagen), standaard UIT.** Nieuwe instellingen per site op de PayNL-pagina: `paynl_express_checkout_enabled` (schakelaar), `paynl_parts_secret` (secret van de Sales Location voor Pay.Parts), `paynl_parts_environment` (`production` of `zero`) en `paynl_apple_domain_association`. Routes `POST paynl/express/{session,quote,order,confirm}` (404 zolang de schakelaar uit staat): een Pay.Parts-sessie voor de wagen, verzendopties en totaal voor een wallet-adres, een order met adres en e-mail uit de wallet via de eigen checkout-component van de site (`checkout.checkout`, dus met alle projectregels) en het koppelen van het Pay.-order-id na controle van referentie en bedrag bij Pay. Zonder Pay.Parts-sessie start `order` een gewone Pay.-transactie met de wallet-methode (2277/2558). `GET /.well-known/apple-developer-merchantid-domain-association` toont de inhoud van de instelling (leeg = 404, los van de schakelaar). `PayNL::startTransaction()` koppelt alleen binnen zo'n express-sessie in plaats van een transactie te starten; daarbuiten ongewijzigd.

## v4.8.1 - 2026-11-06

### Changed
- Betaalmethodes en pinterminals worden elk uur gesynchroniseerd in plaats van elk kwartier.

## Unreleased

### Fixed
- **Cadeaubonboekingen tellen niet meer als "al terugbetaald" in de Pay.nl-koppeling.** ec-core boekt cadeaubonnen als `OrderPayment` met `psp = 'giftcard'`. `PaynlRefundMatcher` negeert die nu in `openCreditOrders()`, `coveredElsewhere()` en de race-controle, zodat een creditorder van een deels met een cadeaubon betaalde order gewoon gekoppeld wordt in plaats van `covered` te worden met een misleidende "dubbel terugbetaald"-log (`MoneyPayment`).

## v4.8.0 - 2026-11-06

### Changed
- **Over op Multicore met `paynl/php-sdk`.** Pay. schakelt Legacy (`rest-api.pay.nl`, `paynl/sdk`) in februari 2027 uit. Transacties, status, terugbetaald bedrag, betaalmethodes en terminals lopen nu via `connect.pay.nl` en `rest.pay.nl`. Geen nieuwe instelling: de bestaande API-token logt in met de gebruikersnaam `token`. Vereist ec-core v4.180.2 of hoger voor de JSON-exchange. Pinbetalingen op de nieuwe route zijn nog niet met een echte terminal getoetst.

## v4.7.1 - 2026-10-28

### Fixed
- **Betalingen met een verkochte cadeaubon tellen niet mee bij het koppelen van Pay.nl-terugbetalingen.** Een creditorder met een betaalde `OrderPayment` met psp `giftcard` gold als al terugbetaald, waardoor een gemengde terugbetaling (deels Pay.nl, deels terug op de bon) niet werd geregistreerd. `MoneyPayment::scope()` laat die betalingen weg in `openCreditOrders`, `coveredElsewhere` en de racecontrole van `PaynlRefundMatcher`.

## v4.5.0 - 2026-10-12

### Changed
- **Een Pay.nl-terugbetaling die nog nergens bij past, wordt eerst opnieuw geprobeerd in plaats van meteen gemeld.** De melding van Pay.nl kwam vaak binnen vóórdat de creditorder in het CMS bestond (eerst terugbetalen bij Pay.nl, seconden later annuleren of de retour verwerken), en gaf dan onterecht de mail "niet gekoppeld". `MatchPaynlRefundJob` probeert het nu direct en daarna met opbouwende tussenpozen (2, 5, 10, 20 en 40 minuten, daarna elk uur, `PaynlRefundRetrySchedule`) tot 24 uur na de eerste melding; pas als het bedrag dan nog nergens bij past, gaan mail, push en orderlog `order.paynl-refund-unmatched` uit. Bij de eerste mislukte poging komt er één orderlog `order.paynl-refund-retrying` met het tijdstip tot wanneer er geprobeerd wordt. Het nachtelijke vangnet `paynl:match-refunds` doet één poging en meldt direct, zoals voorheen. `PaynlRefundMatcher::match()` heeft een tweede argument `$notify` (standaard `true`).

## v4.4.0 - 2026-10-01

### Added
- **De ruwe Pay.nl-staat staat nu op de betaling.** `PayNL::getOrderStatus()` bewaart bij elke statuscheck `paymentDetails.stateName` (PAID, PENDING, VERIFY, CANCEL, EXPIRED, DENIED_xx) in `attributes['psp_state']` met het tijdstip in `attributes['psp_state_at']` (`PaynlTransactionState`). Zo kan de shop een afwijzing door de betaalmethode (Riverty-kredietcheck, `DENIED`) onderscheiden van een klant die zelf afbreekt (`CANCEL`); ec-core ≥ 4.147 leest dit via `OrderPayment::isDeclined()`. De vertaling naar paid/cancelled/pending verandert niet.

## v4.3.3 - 2026-09-21

### Fixed
- **Terugbetaling van het restant na verrekening op rekening.** Is een retour op een order op rekening deels verrekend met het openstaande bedrag (ec-core 4.138.0), dan vergelijkt de matcher een Pay.nl-terugbetaling nu met wat er nog terug moet (`OrderReturn::refundableAmount()`) in plaats van het volle creditbedrag. Met een oudere ec-core blijft het oude gedrag.

## v4.3.2 - 2026-09-21

### Fixed
- **Een terugbetaling die al in het CMS stond, gaf toch een melding "niet gekoppeld".** Een annulering in het CMS maakt een creditorder zonder retour met meteen een betaalde terugbetaling (bijvoorbeeld "Contant"); meldde Pay.nl daarna hetzelfde bedrag, dan zag de matcher geen open creditorder met retour en rapporteerde "Al geregistreerd €0". Dekken niet-Pay.nl-boekingen op creditorders van de bestelling het nieuwe bedrag en staat er niets meer open, dan is de uitkomst nu `covered`: niets geboekt, geen mail, één orderlog `order.paynl-refund-covered` met creditorder en betaalmethode. Pay.nl-boekingen van een andere transactie tellen niet mee, en met een open creditorder blijft het een melding.

## v4.3.1 - 2026-09-18

### Changed
- Het factuurland valt terug op het afleverland en de payload wordt vastgelegd.

## v4.3.0 - 2026-09-17

### Added
- **Terugbetalingen bij Pay.nl worden gekoppeld aan de creditorder van een retour.** `PaynlRefundMatcher` (via `MatchPaynlRefundJob`, gestart door `PaymentRefundReportedEvent` uit ec-core en door het nachtelijke `paynl:match-refunds`) boekt een exact passend bedrag via `RefundRegistrar` en mailt de klant; alles wat niet exact past wordt gemeld met `AdminPaynlRefundUnmatchedMail` en orderlog `order.paynl-refund-unmatched`, en niet geboekt. Vereist dashed-ecommerce-core met `PaymentRefundReportedEvent`; zonder dat event werkt alleen het vangnet.

### Fixed
- **De exchange van een terugbetaling werd weggegooid door de idempotentie-middleware.** De `event_id` van Pay.nl was alleen de transactie-id, dus een `action=refund` weken na `action=paid` werd gededupliceerd tegen de betaling van toen en kwam nooit bij de controller aan. De event-id is nu `<transactie>:<action>` zodra de aanroep een `action` meestuurt (Pay.nl stuurt `new_ppt`, `pending`, `paid`, `cancel`, `refund`, `chargeback`), en zonder `action` de kale transactie-id zoals voorheen. Retries van dezelfde actie worden nog steeds afgevangen.
- Een niet-gekoppelde terugbetaling valt voor de melding terug op de superadmins als er geen meldingsadressen zijn ingesteld; de anti-herhalingssleutel wordt pas geclaimd als de mail echt verstuurd is, zodat een mailstoring de melding niet dertig dagen het zwijgen oplegt.
- Een terugbetaling die intussen al met de hand geregistreerd bleek, laat nu een orderlog `order.paynl-refund-skipped` achter in plaats van geruisloos te verdwijnen.
- `PaynlTransactions::refundedAmount()` doet één API-aanroep (`Transaction::status()`) in plaats van twee.

## v4.1.3 - 2026-07-19

### Fixed
- `PayNL::startTransaction()` gooide `PAY-2008 - Parameter enduser.dob is invalid: Expected value to be of type string, string given` waardoor de betaling niet startte. `date_of_birth` is een ongecaste `date`-kolom en werd als ruwe `Y-m-d`-string (of leeg) doorgegeven, terwijl PayNL `DD-MM-YYYY` verwacht. De fout trad ook op wanneer er geen geboortedatum was ingevuld, omdat de `dob`-key dan met een lege/ongeldige waarde werd meegestuurd. Nieuwe `PayNL::formatDateOfBirth()` zet de waarde om naar `DD-MM-YYYY` en geeft `null` terug bij leeg/whitespace/onparseerbaar/`0000-00-00`/toekomstige datum; de `dob`-key wordt nu alleen meegestuurd als er een geldige datum is.

## v4.0.4 - 2026-05-03

### Fixed
- `PayNL::startTransaction()` gooide `PAY-405 - Parameter 'gender' is invalid: Input is too long, maximum length is 1` als de bestelling een gender-waarde van meer dan 1 teken had (bv. `FEMALE`, `MALE`, `UNKNOWN`). Gender wordt nu genormaliseerd naar `M`, `F` of `null` voordat het naar PayNL gaat. Symptoom in productie: betaallinks toonden de generieke "Er is momenteel geen betaalprovider beschikbaar"-pagina omdat de exception in de `RemainderPaymentController` werd opgevangen.
- Null-safe operators op `$orderPayment->paymentMethod` in `paymentMethod` + `bank` velden van `startTransaction()`. Bij betaallinks is er geen `paymentMethod` gekoppeld aan de `OrderPayment`, wat PHP-warnings veroorzaakte (`Attempt to read property "pinTerminal" on null`).

## 1.0.0 - 202X-XX-XX

- initial release
