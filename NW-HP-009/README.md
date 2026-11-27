# NW-HP-009 (Export/Import with a 3rd Country)

Files `NW-HP-009.AA-BB.PeppolBIS.xml` implement a basic testing scenario for trade with non-EU/EEA businesses for **Import/Export with a 3rd country** of goods and services, where the VAT rate indicated is 0% because one trading partner is not established in a ViDA jurisdiction.

`AA-BB` in the filename indicates the two tax jurisdictions of the seller and buyer, respectively.

## Purpose of the test scenario

This test scenario serves to execute the basic **network "happy path"** of an **import/export invoice**.

The scenario simulates B2B import and export transactions within the ViDA framework.   
For **export**, the seller delivers physical goods and services to a buyer outside any ViDA jurisdiction. The invoice does not charge VAT because the buyer does not fall under ViDA jurisdiction.  
For **import**, a seller from outside the ViDA jurisdiction delivers goods to a buyer under the ViDA regulations. The invoice does not charge VAT because the scenario assumes actual won import from outside the EU/EEA, invoiced prior to import clearance. The invoice does not include services where the place of supply is deemed to be in the EU/EEA and therefore would be using reverse charge (see `NW-HP-009-RC`). Since only goods are invoiced, the bill works as a dedicated customs invoice as well.

> [!NOTE]
> Import/export invoices do not fall under the ViDA reporting obligations. Still, for the purposes of this Pilot test, the choreography assumes that the ViDA-related trading partner extracts and sends a TDD to its relevant tax authority.  
For the non-EU trading partner, no TDD is generated.

The invoice uses the Peppol BIS Billing 3.0 profile.

## Details of the test scenario

### The Participants
*   **Sellers (Accounting Supplier Party):** are available from all participating countries and indicated by the first country code in the filename (`AA`).  
For foreign sellers, a `US` company is available to generate import invoices.
*   **Buyer (Accounting Customer Party):** are available from all participating countries and indicated by the first country code in the filename (`BB`).  
For foreign buyers, a `US` company is available to generate export invoices.
*   **Context:** One of the parties is always registered in different EU/EEA member states and the other from outside the ViDA territories. The chargeable event is a supply of goods and services, therefore constituting an import or export transaction.

### VAT Character of Line Items
The invoice contains three line items, and all are characterized by a **0% VAT rate**.  
The specific tax category used is **"G"** (for export) and **"O"** (for imports - not subject to VAT). The use of `O` for imports avoids failing the rule `BR-G-02` of EN 16931 for `G`, which does require an (EU) "Seller VAT-ID" (`BT-31`). In case a non-EU seller holds a (foreign) VAT registration in the EU, `G` could be used as well.

The line item details are as follows:
*   **Line Item 1:** 3 units of "Great Good" at 102 EUR each (Total: 306 EUR).
*   **Line Item 2:** 7 units of "Another Great Good" at 87 EUR each (Total: 609 EUR).
*   **Line Item 3:** 8 hours of "Super Services" at 123 EUR each (Total: 984 EUR).

**Key VAT Details:**
*   **Tax Category ID:** `G` for sales exporting outside the EU, and `O` for imports from outside the EU, which are not subject to VAT in the EU.
*   **Tax Exemption Reason:** `VATEX-EU-G` for exports which explicitly refer to **"Export outside the EU"**, and `VATEX-EU-O` for imports which are **Not subject to VAT** in the EU.
*   **Total Tax Amount:** The total tax amount for the entire invoice is `0` EUR, as the supply is exempt.


## Choreography of Transaction

### Outbound / sell-side handling:
* C1 sends invoice data to C2 (not in scope of this test scenario).
* C2 generates the source invoice based on the received data (file `NW-HP-009.AA-BB.PeppolBIS.xml`).
* C2 validates the generated source invoice against applicable schematrons (files `supporting-files/NW-HP-009.AA-BB.PeppolBIS-validation.xml`)

* In case the supplier falls under the ViDA regulations, and in the context of this Pilot test scenario:
  * C2 generates the supply-side TDD (file `sample-results/NW-HP-009.AA-BB.PeppolBIS.TDD-C2.xml`)
  * C2 validates the generated supply-side TDD against applicable schematrons (files `supporting-files/NW-HP-009.AA-BB.PeppolBIS.TDD-C2.validation.xml`)

### Transmission process (1/2):

* C2 sends the validated invoice to C3.
* C2 sends the validated supply-side TDD to C5 (according to supplier's VAT ID issuer, and only when inside the ViDA regulations)

### Inbound / buy-side handling of invoice

* C3 receives inbound invoice from C2 (file `NW-HP-009.AA-BB.PeppolBIS.xml`).
* C3 validates the received invoice against applicable schematrons (files `supporting-files/NW-HP-009.AA-BB.PeppolBIS-validation.xml`)
* In case the buyer falls under the ViDA regulations, and in the context of this Pilot test scenario:
  * C3 generates the buy-side TDD (file `sample-results/NW-HP-009.AA-BB.PeppolBIS.TDD-C3.xml`)
  * C3 validates the generated buy-side TDD against applicable schematrons (files `supporting-files/NW-HP-009.AA-BB.PeppolBIS.TDD-C3.validation.xml`)

### Transmission process (2/2):

* C3 sends the validated buy-side TDD to C5 (according to buyer's VAT ID issuer, i.e. only when inside the ViDA regulations). 

### Inbound / Tax Authority handling of TDD
Inbound TDD handling is same at C5A from C2 and at C5B from C3.

* C5 receives inbound TDD from C2/C3, files
  * `sample-results/NW-HP-009.AA-BB.PeppolBIS.TDD-C2.xml` resp.
  * `sample-results/NW-HP-009.AA-BB.PeppolBIS.TDD-C3.xml`.
* C5 validates the received TDD against applicable schematrons, files
  * `supporting-files/NW-HP-009.AA-BB.PeppolBIS.TDD-C2.validation.xml` and
  * `supporting-files/NW-HP-009.AA-BB.PeppolBIS.TDD-C3.validation.xml`.

### Message-level status

* C3 sends positive MLS to C2 (file `sample-results/NW-HP-009.AA-BB.PeppolBIS.MLS-C3.xml`)
* C5A sends positive MLS to C2 (file `sample-results/NW-HP-009.AA-BB.PeppolBIS.MLS-C5A.xml`)
* C5B sends positive MLS to C3 (file `sample-results/NW-HP-009.AA-BB.PeppolBIS.MLS-C5B.xml`)

### Make results available to C1/C4/C6 (out of scope of Testing Scenario)

* Invoice receiver's side
    * C3 generates and sends invoice data available to C4.
    * C3 makes received invoice and TDD available to C4.
    * C3 makes results as confirmed available to C4
* Invoice sender's side
    * C2 makes generated invoice and TDD available to C1.
    * C2 makes received outcome of transmissions available to C1.
* Tax Administration's side
    * C5 makes received TDD available to C6.
    * C5 makes results as confirmed available to C6