# Privacy: Azure Document Intelligence and the Philippine Data Privacy Act

Researched 2027-01-02 from primary sources only: Microsoft Learn, the NPC site (privacy.gov.ph) and the law text it publishes. This is a fact check, not legal advice. Decisions go in ADRs.

## Summary

- Azure Document Intelligence keeps the submitted photo and the analyze result for **24 hours** after the analysis completes, then deletes both. We can delete them sooner with **Delete Analyze Result** (v4.0). Microsoft says the data is "not used for any other purpose". The page does not mention training in those words.
- The data is processed and temporarily stored **in the region of the resource**. **Southeast Asia** appears in an official region list for Document Intelligence. No official page confirms that `prebuilt-layout` v4.0 is deployed there, so this is unverified.
- Under RA 10173 we are the **personal information controller (PIC)** and Microsoft is our **processor (PIP)**. We stay accountable for data sent abroad. We need a lawful basis and a privacy notice that names recipients and the retention period. We also need a processing contract with the content the IRR lists. Breaches must be reported to the NPC and to affected users within **72 hours**. Registration with the NPC depends on thresholds we may cross, because printed documents often contain sensitive personal information.

## Findings

### 1. Retention, deletion, training (Azure)

| Claim | Source |
|---|---|
| Input data and analyze results are "stored temporarily in Azure Storage in the same region". The storage is shared by all customers in the region and logically isolated per subscription and API key. | [Data, privacy, and security for Document Intelligence](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/document-intelligence/data-privacy-security) (updated 2026-12-03) |
| The service "stores submitted input data and analyze results for 24 hours after an analysis operation completes". It deletes both automatically after that. | same |
| Calling **Delete Analyze Result** "permanently deletes the submitted input data and analyze result associated with the request" for all models. | same; [REST: Delete Analyze Result (2024-11-30)](https://learn.microsoft.com/en-us/rest/api/aiservices/document-models/delete-analyze-result?view=rest-aiservices-v4.0%20(2024-11-30)) |
| The FAQ counts the 24 hours "from the time that you submit an analyze request". It says the delete API "marks the results for deletion" and is v4.0 only. The two pages disagree on when the 24 hours start; plan for the longer reading. | [Document Intelligence FAQ](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/faq?view=doc-intel-4.0.0) (updated 2026-11-17) |
| Training: the privacy page says submitted data and results "are not used for any other purpose". **Unverified:** neither page says "not used to train Microsoft models" in those words. The Microsoft DPA / Product Terms are the contractual source; they were not read for this note. | privacy page above; [Microsoft Product Terms: Privacy & Security Terms](https://www.microsoft.com/licensing/terms/product/PrivacyandSecurityTerms) |
| Data is encrypted in transit with HTTPS/TLS. | privacy page above |

### 2. Region (Azure)

| Claim | Source |
|---|---|
| "The incoming data is processed in the same region where the Document Intelligence resource was created." | privacy page above |
| **Southeast Asia** appears in the list of regions for custom neural model *training*. That list is dated 18 Oct 2022. It shows the service runs in Southeast Asia. It is not a list of regions for `prebuilt-layout`. | [Custom neural model: Supported regions](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-neural?view=doc-intel-4.0.0) |
| **Unverified:** that `prebuilt-layout` with API `2024-11-30` runs in Southeast Asia. The Azure products-by-region page did not render for the fetch tool. Check it in the Azure portal when creating the resource. | [Azure products by region](https://azure.microsoft.com/en-us/explore/global-infrastructure/products-by-region/table) |
| **Unverified / not stated:** that *all* data (logs, support access, sub-processors) stays in the region. The docs only say processing and temporary storage happen in-region. | — |

Singapore is outside the Philippines either way, so the cross-border rules below apply whichever region we pick.

### 3. Philippine Data Privacy Act (RA 10173), IRR and NPC circulars

| Topic | What the official text says | Source |
|---|---|---|
| Who is bound | The Act applies even when processing happens outside the Philippines if it concerns Philippine citizens or residents (Sec. 6). | [RA 10173](https://privacy.gov.ph/data-privacy-act/) |
| Sensitive personal information (SPI) | SPI includes data about age, marital status, health, **education**, offences, and IDs "issued by government agencies peculiar to an individual" (SSS numbers, licences, tax returns) (Sec. 3(l)). Student papers and office forms can contain SPI. | RA 10173 |
| Consent | Consent must be "freely given, specific, informed" and "evidenced by written, electronic or recorded means" (Sec. 3(b)). | RA 10173 |
| Lawful basis | Personal information may be processed on one of the Sec. 12 grounds, which include consent and "necessary … to the fulfillment of a contract with the data subject". For SPI, Sec. 13 bans processing unless an exception applies. The usual exception is consent "specific to the purpose prior to the processing". | RA 10173 |
| Privacy notice | Before data enters the system, users must be told: what data, purposes, scope and method, **recipients**, controller identity and contacts, **storage period**, and their rights (Sec. 16(b)). | RA 10173 |
| Outsourcing to a processor | The PIC may subcontract but stays responsible for safeguards (Sec. 14; IRR Sec. 43). The processing must be "governed by a contract or other legal act". The contract must state subject-matter, duration, purpose, data types, and the **geographic location of the processing**. It must bind the processor to act only on documented instructions, including transfers abroad, and to keep data confidential. It must also bind the processor to secure the data and not engage other processors without instruction (IRR Sec. 44). | RA 10173; [IRR](https://privacy.gov.ph/implementing-rules-regulations-data-privacy-act-2012/) |
| Transfer abroad | The PIC is accountable for data "transferred to a third party for processing, whether domestically or internationally". It must use "contractual or other reasonable means to provide a comparable level of protection" (Sec. 21; IRR Sec. 50). No NPC approval step for transfers was found in the Act or the IRR. | RA 10173; IRR |
| Data sharing agreement | Giving data to our *processor* under a subcontracting agreement is **not** "data sharing". Data sharing means disclosure to another *controller*. So a Data Sharing Agreement is not the instrument here; the IRR Sec. 44 contract is. | [NPC Circular 2022-04](https://privacy.gov.ph/wp-content/uploads/2023/05/Circular-2022-04-2.pdf), Sec. 2(E) |
| Security | The PIC must apply organisational, physical and technical measures. It must ensure that third parties processing on its behalf apply them too (Sec. 20(a)–(d)). The PIC must appoint an accountable person, the DPO (Sec. 21(b); IRR Sec. 26(a)). | RA 10173; IRR |
| Breach notification | The NPC and affected data subjects must be notified "within seventy-two (72) hours" of knowledge or reasonable belief of a breach that requires notification (IRR Sec. 38(a)). A breach requires notification when SPI, or information that could enable identity fraud, was likely acquired and there is a "real risk of serious harm" (IRR Sec. 38(b); Act Sec. 20(f)). Every incident must be documented, including those that need no notification (IRR Sec. 41(b)). | IRR; RA 10173 |
| Registration | Registration of all Data Processing Systems is mandatory if **any** of these holds: 250 or more employees; SPI of **1,000 or more individuals**; processing "likely to pose a risk to the rights and freedoms of data subjects" (Circular 2022-04 Sec. 5). A controller using "a system as a service" registers it and says processing is done through a service provider (Sec. 5(B)). Others may register voluntarily or must file a **sworn declaration** (Sec. 6). New systems are registered within 20 days of commencement (Sec. 7). The circular is dated 5 Dec 2022 and takes effect 15 days after publication (Sec. 42). | NPC Circular 2022-04 |

## What the app must do

1. **Call Delete Analyze Result** right after we read each result. Also delete our own copies of the photo and result on a short, stated schedule. Microsoft's deletion does not touch our storage.
2. **Create the Azure resource in Southeast Asia**, after confirming in the portal that `prebuilt-layout` 2024-11-30 is offered there.
3. **Privacy notice before the first cloud scan.** It must name Microsoft Azure as recipient, the country of processing (Singapore), the 24-hour Azure retention and our own retention, the purpose, the DPO contact, and user rights.
4. **Get explicit consent, logged with a timestamp**, at the start of the cloud trial. Treat every document as possibly containing SPI, because Sec. 13 needs consent specific to the purpose. Offer the on-phone path to users who decline.
5. **Accept the Microsoft DPA / Product Terms** as our IRR Sec. 44 contract. Keep a copy, and check it covers the Sec. 44 items, especially geographic location and sub-processors.
6. **Appoint a DPO.** Write a breach runbook that meets the 72-hour NPC and user notice, and keep an incident log.
7. **Register with the NPC, or file the sworn declaration.** Plan to register: SPI of 1,000 or more users is likely once the app grows, and profiling or automated decisions always require registration.
8. **Minimise data:** send only the cropped page and no user identifiers. Don't log OCR text.

## Open questions

- Is `prebuilt-layout` v4.0 actually available in Southeast Asia? Check the portal.
- Does the Microsoft DPA explicitly exclude using customer data to train models, and does it meet each IRR Sec. 44 clause? Read the DPA itself.
- Which lawful basis is best for photos that mostly hold *other people's* data, such as classmates or clients on a form? The law text read here does not address this.
- Does NPC guidance (NPC advisories, not fetched) add rules on cross-border transfer or on minors? Students under 18 may be users.
