# CCLF Random Data

Generates fake Claim and Claim Line Feed (CCLF) files that follow the CMS
Accountable Care Organization – Operational System (ACO-OS) CCLF Information
Packet (IP) Version 43, dated 05/13/2026. Use the files to test CCLF ingestion
and analytics without real patient data.

The specification is in [docs/](docs/), and can also be
[downloaded from CMS](https://www.cms.gov/files/document/cclf-information-packet.pdf).

All of the people, providers, and claims are fake. The data is plausible, but it
is not statistically matched to real Medicare populations.

## Setup

The project is tested on Python 3.14. Install the pinned dependency:

```bash
python3 -m pip install -r requirements.txt
```

## Generating files

Run `main.py` from the root of the repository:

```bash
python3 main.py
```

**Each run first deletes everything in the `_output` directory.**

| Option | Default | Description |
| --- | --- | --- |
| `--beneficiaries` | 2,500 | Number of patients |
| `--providers` | 2,000 | Number of providers |
| `--claims` | 10,000 | Number of claims |
| `--seed` | Random | Seed for the run |
| `--models` | All | Models to write files for, comma separated: `A`, `D`, `C`, `IOTA` |

For example:

```bash
python3 main.py --beneficiaries 100 --providers 200 --claims 400
```

The claims month is set by `claims_year` and `claims_month` at the top of
`main.py`. The default is August 2024.

Each run prints its seed. To generate the same files again, pass the seed back
using the same version of Faker:

```bash
python3 main.py --seed 12345
```

## Output

Files are dated the first of the month after the claims. For example, August 2024
claims are written to `_output/240901`, with a folder for each file type:

| Folder | Contents | Claim types |
| --- | --- | --- |
| `CCLF0` | Summary statistics | |
| `CCLF1` | Part A claims header | 10, 20, 30, 40, 50, 60, 61 |
| `CCLF2` | Part A revenue center detail | 10, 20, 30, 40, 50, 60, 61 |
| `CCLF3` | Part A procedure codes, only for claims with procedures | 60, 61 |
| `CCLF4` | Part A diagnosis codes, one record per diagnosis | 10, 20, 30, 40, 50, 60, 61 |
| `CCLF5` | Part B physicians | 71, 72 |
| `CCLF6` | Part B DME | 81, 82 |
| `CCLF7` | Part D | 01, 02, 03 |
| `CCLF8` | Beneficiary demographics | |
| `CCLF9` | Beneficiary cross-reference, only for patients with an MBI change | |
| `CCLFA` | Part A benefit enhancement and demonstration codes | 10, 20, 30, 40, 50, 60, 61 |
| `CCLFB` | Part B benefit enhancement and demonstration codes | 71, 72 |

Each folder has a copy of its file for each model and run type, named as described
in the PDF. For example, `P.A1234.ACO.ZC1Y24.D240901.T0102030` is the CCLF1 file
for a Shared Savings Program ACO's monthly delivery.

| Model | Filename prefix | Run types |
| --- | --- | --- |
| Shared Savings Program (`A`) | `P.A####.ACO` | Monthly (`Y`) and run-out (`R`) |
| ACO REACH (`D`) | `P.D####.ACO` | Monthly (`Y`) and run-out (`R`) |
| KCC (`C`) | `P.C####.ACO` | Monthly (`Y`) |
| IOTA (`IOTA`) | `P.IOTA###.PRT` | Monthly (`Y`) |

VTAPM (retired in IP 41), and PCF and the KCC KCF option (retired in IP 42), no longer
get files. Only Shared Savings Program and IOTA files include the CCLF0 detail records
(Table 26).

Every model gets the same data. To test a single ACO's delivery, for example with a
pipeline that loads one customer, pass `--models A`.

Temporary files used during generation are in `_output/cache`.

## How the data fits together

- **Patients** have an age, sex, and home state, conditions that fit their age and
  sex, regular drugs, and a care team of local providers. Each run covers a market
  of 3 states, and 95% of patients live there.
- **Claims** are each for one reason: one of the patient's conditions, or an acute
  or routine reason. The claim's diagnoses, DRG, procedures, services, and DME
  follow from that reason. Part D claims are for the patient's regular drugs. A
  claim only appears in the files for its claim type, with the same ID, patient,
  and dates in each.
- **Field values** such as DRGs, bill types, and revenue centers follow from the
  claim type. Medicare status follows from age and ESRD.
- **Volume** favors sicker patients, so most patients have few claims and some have
  none.
- **Related claims** appear in Part A, Part B, and DME. Some original claims have a
  cancellation claim with the same amounts, and some of those also have an
  adjustment claim. Related claims share the natural key described in the PDF.
- **Part D** follows the IP 39 layout and later: the prescriber ID
  (`CLM_PRSBNG_PRVDR_GNRC_ID_NUM`, 35 characters) is at positions 196–230, and its old
  position, 118–137, is blank. Records are 230 characters.
- **Part D** has final action claims only. Deleted claims have a blank NDC and a $0
  payment.
- **Alcohol and substance abuse codes** from Appendix A of the PDF are excluded,
  because CMS removes those claims from the CCLFs.

The clinical codes and rules are in
[utils/reference/clinical.py](utils/reference/clinical.py). Rates such as the share
of each claim type are at the top of [utils/caches.py](utils/caches.py). The other
tables in [utils/reference/](utils/reference/) list the valid codes for each field.

## Limitations

- Each run covers one month, so there is no patient history over time.
- Events within the month are not ordered, so a hospital stay is not necessarily
  followed by related care, and stays can overlap other care. There are no
  readmission patterns.
- The clinical codes, DRG mappings, BETOS values, and condition rates are samples
  that have not been checked against official sources. Check them against current
  code sets before relying on them, especially for risk scoring.
- NDCs use a fake labeler code, so they will not match a real drug database.
- Amounts and demonstration codes in CCLFA and CCLFB are random, as are some other
  details such as dispense as written codes in CCLF7.

## Tests

The tests generate files in a temporary directory, then check them against the
field layouts in the PDF and for consistency across files. They do not touch the
`_output` directory.

```bash
python3 -m unittest discover tests
```

The expected field layouts are in [tests/layouts.py](tests/layouts.py).

## Resources

- [Beneficiary Dual Status Code](https://resdac.org/cms-data/variables/edual1-12)
- [Carrier Claim Payment Denial Code](https://resdac.org/cms-data/variables/carrier-claim-payment-denial-code)
- [Claim Diagnosis Code I Diagnosis Present on Admission (POA) Indicator Code (FFS)](https://resdac.org/cms-data/variables/claim-diagnosis-code-i-diagnosis-present-admission-poa-indicator-code-ffs)
- [Claim Frequency Code (FFS)](https://resdac.org/cms-data/variables/claim-frequency-code-ffs)
- [Claim Medicare Non-Payment Reason Code](https://resdac.org/cms-data/variables/claim-medicare-non-payment-reason-code)
- [Claim Service Classification Type Code Table](https://resdac.org/cms-data/variables/claim-service-classification-type-code-ffs)
- [Claim Source Inpatient Admission Code (FFS)](https://resdac.org/cms-data/variables/claim-source-inpatient-admission-code-ffs)
- [Line CMS Provider Specialty Code](https://resdac.org/cms-data/variables/line-cms-provider-specialty-code)
- [Line CMS Type Service Code](https://resdac.org/cms-data/variables/line-cms-type-service-code)
- [Line Place Of Service Code (FFS)](https://resdac.org/cms-data/variables/line-place-service-code-ffs)
- [Line Primary Payer Code (if not Medicare)](https://resdac.org/cms-data/variables/line-primary-payer-code-if-not-medicare)
- [Line Processing Indicator Code](https://resdac.org/cms-data/variables/line-processing-indicator-code)
- [NCH Primary Payer Code (if not Medicare)](https://resdac.org/cms-data/variables/nch-primary-payer-code-if-not-medicare)
- [Patient Discharge Status Code (FFS)](https://resdac.org/cms-data/variables/patient-discharge-status-code-ffs)
- [Revenue Center APC or HIPPS Code](https://resdac.org/cms-data/variables/revenue-center-apc-or-hipps-code)
- [Revenue Center Code (FFS)](https://resdac.org/cms-data/variables/revenue-center-code-ffs)
- [FIPS State and County Codes](https://transition.fcc.gov/oet/info/maps/census/fips/fips.txt)
