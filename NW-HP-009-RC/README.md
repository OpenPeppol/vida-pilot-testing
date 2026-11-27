# NW-HP-009-RC (Acquisition of Services from a Foreign Business)

Files `NW-HP-009-RC.AA-BB.PeppolBIS.xml` implement a basic testing scenario for trade with non-EU/EEA businesses for **acquisition of services rendered by a business from a 3rd country** of services, where the VAT rate indicated is 0% because the buying trading partner is established in a ViDA jurisdiction, but the seller is not.

`AA-BB` in the filename indicates the two tax jurisdictions of the seller and buyer, respectively.

## Purpose of the test scenario

This test scenario serves to execute the basic **network "happy path"** of an **import invoice for services**.

The scenario simulates B2B import and export transactions within the ViDA framework.  
For import, a seller from outside the ViDA jurisdiction delivers services to a buyer under the ViDA regulations. The invoice does not charge VAT as the place of supply is deemed to be in the EU/EEA and therefore uses using reverse charge.

> [!NOTE]
> Import invoices do not fall under the ViDA reporting obligations, even though they are using the `AE` VAT category. Still, for the purposes of this Pilot test, the choreography assumes that the ViDA-related trading partner extracts and sends a TDD to its relevant tax authority.  
For the non-EU trading partner, no TDD is generated.

The invoice uses the Peppol BIS Billing 3.0 profile.

## Details of the test scenario

### The Participants
*   The **Seller (Accounting Supplier Party):** is a foreign company (`US`) and indicated by the first country code in the filename (`AA`).  
> [!NOTE]
> For the sake of this Pilot, the seller has registered as a foreign business in an EU country (`DE`) and obtained a VAI-ID. From VAT perspective, this is not required, but would lead to a `C3` TDD without a seller VAT ID (`BT-31`) which is currently ([Peppol TDD v1.1](https://test-docs.peppol.eu/vida/Vida-tdd)) required to generate an Invoice UUID (`TDT-017`)
*   **Buyer (Accounting Customer Party):** are available from all participating ViDA countries and indicated by the first country code in the filename (`BB`).  
*   **Context:** The selling party is always a non-EU/EEA business in this scenario; the buyer is registered in a EU/EEA member states. The chargeable event is a supply of services, therefore triggering reverse charge at the place of business of the buyer.

### VAT Character of Line Items
The invoice contains one line items, which is characterized by a **0% VAT rate** with a tax category of **"AE"** (for reverse charge):
*   **Line Item 1:** 8 hours of "Super Services" at 123 EUR each (Total: 984 EUR).

**Key VAT Details:**
*   **Tax Category ID:** `AE` for reverse charge.
*   **Tax Exemption Reason:** `VATEX-EU-AE` corresponding to `AE` tax category.
*   **Total Tax Amount:** The total tax amount for the entire invoice is `0` EUR, as the supply is exempt.


## Choreography of Transaction

### Outbound / sell-side handling:
* C1 sends invoice data to C2 (not in scope of this test scenario).
* C2 generates the source invoice based on the received data (file `NW-HP-009-RC.AA-BB.PeppolBIS.xml`).
* C2 validates the generated source invoice against applicable schematrons (files `supporting-files/NW-HP-009-RC.AA-BB.PeppolBIS-validation.xml`)
* C2 as a non-ViDA business does not generate a TDD from the invoice.

### Transmission process (1/2):

* C2 sends the validated invoice to C3.
* There is no supply-side TDD for C2 to send.

### Inbound / buy-side handling of invoice

* C3 receives inbound invoice from C2 (file `NW-HP-009-RC.AA-BB.PeppolBIS.xml`).
* C3 validates the received invoice against applicable schematrons (files `supporting-files/NW-HP-009-RC.AA-BB.PeppolBIS-validation.xml`)
* C3 generates the buy-side TDD (file `sample-results/NW-HP-009-RC.AA-BB.PeppolBIS.TDD-C3.xml`)
* C3 validates the generated buy-side TDD against applicable schematrons (files `supporting-files/NW-HP-009-RC.AA-BB.PeppolBIS.TDD-C3.validation.xml`)

### Transmission process (2/2):

* C3 sends the validated buy-side TDD to C5 (according to buyer's VAT ID issuer).  
For this to work it is (currently - TDD v1.1) required that the seller (in this case a non-EU business) also holds a valid EU VAT-ID. This is possible for non-established businesses in all EU member states, but not generally required to sell and invoice services into the ViDA jurisdiction.

### Inbound / Tax Authority handling of TDD
Inbound TDD handling happens in the role of `C5B` only in this scenario, from `C3`.

* C5B receives inbound TDD from C3, file
  * `sample-results/NW-HP-009-RC.AA-BB.PeppolBIS.TDD-C3.xml`.
* C5B validates the received TDD against applicable schematrons, files
  * `supporting-files/NW-HP-009-RC.AA-BB.PeppolBIS.TDD-C3.validation.xml`.

### Message-level status

* C3 sends positive MLS to C2 (file `sample-results/NW-HP-009-RC.AA-BB.PeppolBIS.MLS-C3.xml`)
* C5B sends positive MLS to C3 (file `sample-results/NW-HP-009-RC.AA-BB.PeppolBIS.MLS-C5B.xml`)

### Make results available to C1/C4/C6 (out of scope of Testing Scenario)

* Invoice receiver's side
    * C3 generates and sends invoice data available to C4.
    * C3 makes received invoice and TDD available to C4.
    * C3 makes results as confirmed available to C4
* Invoice sender's side
    * C2 makes generated invoice available to C1.
    * C2 makes received outcome of transmissions available to C1.
* Tax Administration's side
    * C5 makes received TDD available to C6.
    * C5 makes results as confirmed available to C6