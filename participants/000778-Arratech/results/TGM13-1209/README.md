# Arratech (PSE000778) — test run `TGM13-1209`

Arratech's outbound tests in the TGM-13 week (NW-HP-009 and NW-HP-009-RC, import/export with a third country). Sent **2026-12-09 14:14 UTC** (test 21: **2026-12-10 09:54 UTC**) from Arratech's production platform on the **Peppol test** network. Arratech is C2 in every test.

* **Test numbers and document numbers (BT-1)** are those in the shared TGM-13 tracker.
* **Customisation**, per this repository's usage notes: the seller endpoint `001109` replaced with our own `000778`, and the buyer endpoint `001110` replaced with the receiving provider's.
* **SBDH:** `COUNTRY_C1` = the seller's country, `MLS_TYPE` = `ALWAYS_SEND`.

## Result

| Test | Scenario | Seller → buyer | C3 | MLS from C3 | C2 TDD | MLS from C5 on the TDD |
|---|---|---|---|---|---|---|
| 8 | NW-HP-009 | US → SE | Playground `001110` | `AP` | none (non-ViDA seller) | – |
| 9 | NW-HP-009 | SE → US | Playground `001110` | `AP` | to SE `0242:001111` | `AP` |
| 10 | NW-HP-009-RC | US → SE | Playground `001110` | `AP` | none (non-ViDA seller) | – |
| 12 | NW-HP-009 | US → IE | QITS `000725` | `AB` | none (non-ViDA seller) | – |
| 15 | NW-HP-009 | IE → US | QITS `000725` | `AB` | to IE `0242:000971` | `AP` |
| 18 | NW-HP-009-RC | US → IE | QITS `000725` | `AB` | none (non-ViDA seller) | – |
| 21 | NW-HP-009-RC | US → SE | Billit `000076` | `AP` | none (non-ViDA seller) | – |

All 7 invoices were delivered. Both TDDs were accepted. Their `DocumentScope` is `INTL`.

## Observations

* **No buyer-side TDD for imports.** The import samples carry no seller VAT ID (BT-31). The TDD specification v1.1.0, section 2.2.6, says that without BT-31 no invoice UUID is calculated and no TDD is created. As C3 for the import tests we received, we therefore sent no TDD. The NW-HP-009 README says the ViDA-side partner sends one, so the scenario and the specification disagree here.
* **The Irish C5 sends its MLS more than once.** For test 15 we received the same MLS (`cbc:ID` `a3cb7050-1c49-465f-818c-3f763a2944f4`) three times, each in a separate AS4 message. This has happened for 10 of our TDDs to the Irish C5 since 26 Nov.
* **Not received:** tests 16 (EDICOM) and 17 (Inexchange), exports to our US buyer, never reached us.

## Files

Under `NW-HP-009/results/TGM13-1209/` and `NW-HP-009-RC/results/TGM13-1209/`, named by document number:

* `.sent-SBD.xml` — the invoice as sent
* `.MLS-Invoice-C3-C2.xml` — C3's MLS on the invoice
* `.TDD-C2.xml` — C2's TDD (tests 9 and 15)
* `.MLS-TDD-C5-C2.xml` — C5's MLS on the TDD (tests 9 and 15; for test 15, the first of the three copies)
