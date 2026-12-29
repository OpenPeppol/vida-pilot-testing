
# Peppol ViDA Pilot Testing - Master Data

## Test Company Master Data

Generated invoices use a set of test buying and selling entities from all jurisdicitions in the ViDA Pilot project.

Each company master data record uses a full set of syntactically valid (but fictitious) field values.

### Overview table
The following table is an overview of current companies used:


Role|VAT-ID|Business Name|Country|Tax Jurisdiction|City|Participant ID (Peppol Playground)
----|------|-------------|-------|----------------|----|--------------------
Seller|SE556123456701|Sverige Seller Business AB|SE|SE|Stockholm|9913:001109-vidapilot.SE556123456701
Seller|BE0123456749|Belga Commerce BV/SRL|BE|BE|Brussel|9913:001109-vidapilot.be0123456749
Seller|ATU99887766|AT-Verkauf GmbH|AT|AT|Wien|9913:001109-vidapilot.ATU99887766
Seller|FI12345678|Suomi Myynti Oy|FI|FI|Helsinki|9913:001109-vidapilot.FI12345678
Seller|NO123456785MVA|Norge Salg AS|NO|NO|Oslo|9913:001109-vidapilot.NO123456785MVA
Seller|DK87654321|Danmark Salg A/S|DK|DK|København V|9913:001109-vidapilot.DK87654321
Seller|IE9876543T|Irish Sales & Distribution Ltd|IE|IE|Dublin 2|9913:001109-vidapilot.IE9876543T
Seller|DE234765123*|Peter Seller, Inc.|US|DE*|New York|9913:001109-vidapilot.0845123000014
Seller|ESA20046090|Almacenes de Patatas SA|ES|ES-SS|Gipuzkoa|9913:001109-vidapilot.ESA20046090
Buyer|FI12345671|Ostaja Finland Oy|FI|FI|Helsinki|9913:001110-vidapilot.FI12345671
Buyer|NO234567896MVA|Kjøper Norge AS|NO|NO|Oslo|9913:001110-vidapilot.NO234567896MVA
Buyer|ATU12345679|Österr. Abnehmer GmbH|AT|AT|Wien|9913:001110-vidapilot.ATU12345679
Buyer|DK12345674|Køber Danmark ApS|DK|DK|København|9913:001110-vidapilot.DK12345674
Buyer|SE553456789101|Köpare Sverige AB|SE|SE|Stockholm|9913:001110-vidapilot.SE553456789101
Buyer|BE0765432146|Belga Aankoper / Belga Acheteur BV/SRL|BE|BE|Bruxelles|9913:001110-vidapilot.BE0765432146
Buyer|IE1234567FA|Dublin Purchasing Ltd|IE|IE|Dublin 2|9913:001110-vidapilot.IE1234567FA
Buyer||Larry Importer, Inc.|US||San Mateo|9913:001110-vidapilot.0012345000010
Buyer|ESA20021960|Danisco Flexible SA|ES|ES-SS|Donostia-San Sebastián|9913:001110-vidapilot.ESA20021960

*\* US-based seller with an EU VAT registration in Germany to invoice B2B services*

### Scope of fields and records

Additionally, local identifiers (as required) are available.

For sellers, also payment information (SEPA IBANs) are generated.

The set of fields is expected to be extended as more test scnearios are implemented.

The set of records is expected to extend as more tax jurisdiction are added to the project.
