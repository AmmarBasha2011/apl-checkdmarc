# مكتبة checkdmarc للغة APL

مكتبة checkdmarc للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `checkdmarc`.

## التثبيت

```
عمار مكتبة تحميل checkdmarc
```

أو من داخل مشروعك:

```apl
استورد checkdmarc
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `checkdmarc`، فلازم تكون متسطبة:

```
pip install checkdmarc
```

## الكلمات اللي بتضيفها

**235 عنصراً عربياً** (الدوال: 171، الثوابت: 64).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `تشيكدمارك_اوتبوت_إلى_ملف` | `checkdmarc.output_to_file` | دالة |
| `تشيكدمارك_بيمي_BIMI_بارس_نتيجة` | `checkdmarc.bimi.BIMIParseResult` | دالة |
| `تشيكدمارك_بيمي_BIMI_تاج_قيمة` | `checkdmarc.bimi.BIMITagValue` | دالة |
| `تشيكدمارك_بيمي_BIMI_تشيك_نتيجة` | `checkdmarc.bimi.BIMICheckResult` | دالة |
| `تشيكدمارك_بيمي_BIMI_خطأ` | `checkdmarc.bimi.BIMIError` | دالة |
| `تشيكدمارك_بيمي_BIMI_ريكورد_نوت_فاوند` | `checkdmarc.bimi.BIMIRecordNotFound` | دالة |
| `تشيكدمارك_بيمي_BIMI_ريكورد_ين_ورونج_لوكاتيون` | `checkdmarc.bimi.BIMIRecordInWrongLocation` | دالة |
| `تشيكدمارك_بيمي_BIMI_سينتاكس_خطأ` | `checkdmarc.bimi.BIMISyntaxError` | دالة |
| `تشيكدمارك_بيمي_BIMI_كويري_نتيجة` | `checkdmarc.bimi.BIMIQueryResult` | دالة |
| `تشيكدمارك_بيمي_SPF_ريكورد_فاوند_وهير_BIMI_ريكورد_شاولد_بي` | `checkdmarc.bimi.SPFRecordFoundWhereBIMIRecordShouldBe` | دالة |
| `تشيكدمارك_بيمي_SVG_ميتاداتا` | `checkdmarc.bimi.SVGMetadata` | دالة |
| `تشيكدمارك_بيمي_بارس_بيمي_ريكورد` | `checkdmarc.bimi.parse_bimi_record` | دالة |
| `تشيكدمارك_بيمي_تشيك_بيمي` | `checkdmarc.bimi.check_bimi` | دالة |
| `تشيكدمارك_بيمي_تشيك_سفج_ريكويريمينتس` | `checkdmarc.bimi.check_svg_requirements` | دالة |
| `تشيكدمارك_بيمي_جلب_سفج_ميتاداتا` | `checkdmarc.bimi.get_svg_metadata` | دالة |
| `تشيكدمارك_بيمي_جلب_سيرتيفيكات_ميتاداتا` | `checkdmarc.bimi.get_certificate_metadata` | دالة |
| `تشيكدمارك_بيمي_سيرتيفيكات_ميتاداتا` | `checkdmarc.bimi.CertificateMetadata` | دالة |
| `تشيكدمارك_بيمي_كويري_بيمي_ريكورد` | `checkdmarc.bimi.query_bimi_record` | دالة |
| `تشيكدمارك_بيمي_مولتيبل_BIMI_ريكوردس` | `checkdmarc.bimi.MultipleBIMIRecords` | دالة |
| `تشيكدمارك_بيمي_ونريلاتيد_TXT_ريكورد_فاوند_عند_BIMI` | `checkdmarc.bimi.UnrelatedTXTRecordFoundAtBIMI` | دالة |
| `تشيكدمارك_بيمي_يكستراكت_لوجو_فروم_سيرتيفيكات` | `checkdmarc.bimi.extract_logo_from_certificate` | دالة |
| `تشيكدمارك_بيمي_ينفاليد_BIMI_تاج` | `checkdmarc.bimi.InvalidBIMITag` | دالة |
| `تشيكدمارك_بيمي_ينفاليد_BIMI_تاج_قيمة` | `checkdmarc.bimi.InvalidBIMITagValue` | دالة |
| `تشيكدمارك_بيمي_ينفاليد_BIMI_ينديكاتور_URI` | `checkdmarc.bimi.InvalidBIMIIndicatorURI` | دالة |
| `تشيكدمارك_تشيك_دومينس` | `checkdmarc.check_domains` | دالة |
| `تشيكدمارك_تشيك_نس` | `checkdmarc.check_ns` | دالة |
| `تشيكدمارك_دمارك_DMARC_تاج_ديتيلس` | `checkdmarc.dmarc.DMARCTagDetails` | دالة |
| `تشيكدمارك_دمارك_DMARC_تاج_طبّق` | `checkdmarc.dmarc.DMARCTagMap` | دالة |
| `تشيكدمارك_دمارك_DMARC_تاج_طبّق_عنصر` | `checkdmarc.dmarc.DMARCTagMapItem` | دالة |
| `تشيكدمارك_دمارك_DMARC_تاج_طبّق_عنصر_ويث_افتراضي` | `checkdmarc.dmarc.DMARCTagMapItemWithDefault` | دالة |
| `تشيكدمارك_دمارك_DMARC_تاج_طبّق_عنصر_ويث_افتراضي_اند_قيم` | `checkdmarc.dmarc.DMARCTagMapItemWithDefaultAndValues` | دالة |
| `تشيكدمارك_دمارك_DMARC_تاج_طبّق_عنصر_ويث_قيم` | `checkdmarc.dmarc.DMARCTagMapItemWithValues` | دالة |
| `تشيكدمارك_دمارك_DMARC_تاج_قيمة` | `checkdmarc.dmarc.DMARCTagValue` | دالة |
| `تشيكدمارك_دمارك_DMARC_تاج_قيمة_ويث_ديسكريبتيون` | `checkdmarc.dmarc.DMARCTagValueWithDescription` | دالة |
| `تشيكدمارك_دمارك_DMARC_خطأ` | `checkdmarc.dmarc.DMARCError` | دالة |
| `تشيكدمارك_دمارك_DMARC_خطأ_بيانات` | `checkdmarc.dmarc.DMARCErrorData` | دالة |
| `تشيكدمارك_دمارك_DMARC_خطأ_ريسولتس` | `checkdmarc.dmarc.DMARCErrorResults` | دالة |
| `تشيكدمارك_دمارك_DMARC_ريبورت_يميل_ادريس_ميسينج_MX_ريكوردس` | `checkdmarc.dmarc.DMARCReportEmailAddressMissingMXRecords` | دالة |
| `تشيكدمارك_دمارك_DMARC_ريسولتس` | `checkdmarc.dmarc.DMARCResults` | دالة |
| `تشيكدمارك_دمارك_DMARC_ريكورد` | `checkdmarc.dmarc.DMARCRecord` | دالة |
| `تشيكدمارك_دمارك_DMARC_ريكورد_ستارتس_ويث_وهيتيسباك` | `checkdmarc.dmarc.DMARCRecordStartsWithWhitespace` | دالة |
| `تشيكدمارك_دمارك_DMARC_ريكورد_كويري_ريسولتس` | `checkdmarc.dmarc.DMARCRecordQueryResults` | دالة |
| `تشيكدمارك_دمارك_DMARC_ريكورد_نوت_فاوند` | `checkdmarc.dmarc.DMARCRecordNotFound` | دالة |
| `تشيكدمارك_دمارك_DMARC_ريكورد_ويث_ديسكريبتيونس` | `checkdmarc.dmarc.DMARCRecordWithDescriptions` | دالة |
| `تشيكدمارك_دمارك_DMARC_ريكورد_ين_ورونج_لوكاتيون` | `checkdmarc.dmarc.DMARCRecordInWrongLocation` | دالة |
| `تشيكدمارك_دمارك_DMARC_سينتاكس_خطأ` | `checkdmarc.dmarc.DMARCSyntaxError` | دالة |
| `تشيكدمارك_دمارك_SPF_ريكورد_فاوند_وهير_DMARC_ريكورد_شاولد_بي` | `checkdmarc.dmarc.SPFRecordFoundWhereDMARCRecordShouldBe` | دالة |
| `تشيكدمارك_دمارك_بارس_دمارك_ريبورت_وري` | `checkdmarc.dmarc.parse_dmarc_report_uri` | دالة |
| `تشيكدمارك_دمارك_بارس_دمارك_ريكورد` | `checkdmarc.dmarc.parse_dmarc_record` | دالة |
| `تشيكدمارك_دمارك_بارسيد_DMARC_ريبورت_URI` | `checkdmarc.dmarc.ParsedDMARCReportURI` | دالة |
| `تشيكدمارك_دمارك_بارسيد_DMARC_ريكورد` | `checkdmarc.dmarc.ParsedDMARCRecord` | دالة |
| `تشيكدمارك_دمارك_بارسيد_DMARC_ريكورد_ويث_ديسكريبتيونس` | `checkdmarc.dmarc.ParsedDMARCRecordWithDescriptions` | دالة |
| `تشيكدمارك_دمارك_تشيك_دمارك` | `checkdmarc.dmarc.check_dmarc` | دالة |
| `تشيكدمارك_دمارك_تشيك_ويلدكارد_دمارك_ريبورت_اوثوريزاتيون` | `checkdmarc.dmarc.check_wildcard_dmarc_report_authorization` | دالة |
| `تشيكدمارك_دمارك_جلب_دمارك_تاج_ديسكريبتيون` | `checkdmarc.dmarc.get_dmarc_tag_description` | دالة |
| `تشيكدمارك_دمارك_جلب_دمارك_ريكورد` | `checkdmarc.dmarc.get_dmarc_record` | دالة |
| `تشيكدمارك_دمارك_فيريفي_دمارك_ريبورت_ديستيناتيون` | `checkdmarc.dmarc.verify_dmarc_report_destination` | دالة |
| `تشيكدمارك_دمارك_كويري_دمارك_ريكورد` | `checkdmarc.dmarc.query_dmarc_record` | دالة |
| `تشيكدمارك_دمارك_مولتيبل_DMARC_ريكوردس` | `checkdmarc.dmarc.MultipleDMARCRecords` | دالة |
| `تشيكدمارك_دمارك_ونريلاتيد_TXT_ريكورد_فاوند_عند_DMARC` | `checkdmarc.dmarc.UnrelatedTXTRecordFoundAtDMARC` | دالة |
| `تشيكدمارك_دمارك_ونفيريفيد_دماركوري_ديستيناتيون` | `checkdmarc.dmarc.UnverifiedDMARCURIDestination` | دالة |
| `تشيكدمارك_دمارك_ينفاليد_DMARC_تاج` | `checkdmarc.dmarc.InvalidDMARCTag` | دالة |
| `تشيكدمارك_دمارك_ينفاليد_DMARC_تاج_قيمة` | `checkdmarc.dmarc.InvalidDMARCTagValue` | دالة |
| `تشيكدمارك_دمارك_ينفاليد_DMARC_ريبورت_URI` | `checkdmarc.dmarc.InvalidDMARCReportURI` | دالة |
| `تشيكدمارك_دنسيك_تشيك_دنسيك` | `checkdmarc.dnssec.check_dnssec` | دالة |
| `تشيكدمارك_دنسيك_تيست_دنسيك` | `checkdmarc.dnssec.test_dnssec` | دالة |
| `تشيكدمارك_دنسيك_جلب_تلسا_ريكوردس` | `checkdmarc.dnssec.get_tlsa_records` | دالة |
| `تشيكدمارك_دنسيك_جلب_دنسكي` | `checkdmarc.dnssec.get_dnskey` | دالة |
| `تشيكدمارك_دومين_تشيك_نتيجة` | `checkdmarc.DomainCheckResult` | دالة |
| `تشيكدمارك_ريسولتس_إلى_جسون` | `checkdmarc.results_to_json` | دالة |
| `تشيكدمارك_ريسولتس_إلى_كسف` | `checkdmarc.results_to_csv` | دالة |
| `تشيكدمارك_ريسولتس_إلى_كسف_روس` | `checkdmarc.results_to_csv_rows` | دالة |
| `تشيكدمارك_سبف_SPFA_ميتشانيسم` | `checkdmarc.spf.SPFAMechanism` | دالة |
| `تشيكدمارك_سبف_SPF_تضمين_لوب` | `checkdmarc.spf.SPFIncludeLoop` | دالة |
| `تشيكدمارك_سبف_SPF_تضمين_ميتشانيسم` | `checkdmarc.spf.SPFIncludeMechanism` | دالة |
| `تشيكدمارك_سبف_SPF_تو_كثير_DNS_لوكوبس` | `checkdmarc.spf.SPFTooManyDNSLookups` | دالة |
| `تشيكدمارك_سبف_SPF_تو_كثير_فويد_DNS_لوكوبس` | `checkdmarc.spf.SPFTooManyVoidDNSLookups` | دالة |
| `تشيكدمارك_سبف_SPF_خطأ` | `checkdmarc.spf.SPFError` | دالة |
| `تشيكدمارك_سبف_SPF_ريديريكت` | `checkdmarc.spf.SPFRedirect` | دالة |
| `تشيكدمارك_سبف_SPF_ريديريكت_لوب` | `checkdmarc.spf.SPFRedirectLoop` | دالة |
| `تشيكدمارك_سبف_SPF_ريكورد_نوت_فاوند` | `checkdmarc.spf.SPFRecordNotFound` | دالة |
| `تشيكدمارك_سبف_SPF_سينتاكس_خطأ` | `checkdmarc.spf.SPFSyntaxError` | دالة |
| `تشيكدمارك_سبف_SPF_كويري_ريسولتس` | `checkdmarc.spf.SPFQueryResults` | دالة |
| `تشيكدمارك_سبف_SPF_ميتشانيسم` | `checkdmarc.spf.SPFMechanism` | دالة |
| `تشيكدمارك_سبف_بارس_سبف_ريكورد` | `checkdmarc.spf.parse_spf_record` | دالة |
| `تشيكدمارك_سبف_بارسيد_SPFMX_ميتشانيسم` | `checkdmarc.spf.ParsedSPFMXMechanism` | دالة |
| `تشيكدمارك_سبف_بارسيد_SPF_ريكورد` | `checkdmarc.spf.ParsedSPFRecord` | دالة |
| `تشيكدمارك_سبف_بارسيد_SPF_ريكورد_خطأ` | `checkdmarc.spf.ParsedSPFRecordError` | دالة |
| `تشيكدمارك_سبف_بارسيد_SPF_ريكورد_سوكسيس` | `checkdmarc.spf.ParsedSPFRecordSuccess` | دالة |
| `تشيكدمارك_سبف_بتر_طابق` | `checkdmarc.spf.ptr_match` | دالة |
| `تشيكدمارك_سبف_تشيك_سبف` | `checkdmarc.spf.check_spf` | دالة |
| `تشيكدمارك_سبف_جلب_سبف_ريكورد` | `checkdmarc.spf.get_spf_record` | دالة |
| `تشيكدمارك_سبف_سبفدنس_لوكوب_ميتشانيسم` | `checkdmarc.spf.SPFDNSLookupMechanism` | دالة |
| `تشيكدمارك_سبف_كويري_سبف_ريكورد` | `checkdmarc.spf.query_spf_record` | دالة |
| `تشيكدمارك_سبف_مولتيبل_سبفرتكست_ريكوردس` | `checkdmarc.spf.MultipleSPFRTXTRecords` | دالة |
| `تشيكدمارك_سبف_ونديكودابل_تشاراكتيرس_ين_TXT_ريكورد` | `checkdmarc.spf.UndecodableCharactersInTXTRecord` | دالة |
| `تشيكدمارك_سمتب_MX_ريسولتس_سوكسيس` | `checkdmarc.smtp.MXResultsSuccess` | دالة |
| `تشيكدمارك_سمتب_MX_ريسولتس_فيلور` | `checkdmarc.smtp.MXResultsFailure` | دالة |
| `تشيكدمارك_سمتب_SMTP_خطأ` | `checkdmarc.smtp.SMTPError` | دالة |
| `تشيكدمارك_سمتب_تشيك_مكس` | `checkdmarc.smtp.check_mx` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_SPF_ريكورد_فاوند_وهير_تلسربت_شاولد_بي` | `checkdmarc.smtp_tls_reporting.SPFRecordFoundWhereTLSRPTShouldBe` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_بارس_سمتب_تلس_ريبورتينج_ريكورد` | `checkdmarc.smtp_tls_reporting.parse_smtp_tls_reporting_record` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_بارسيد_سمتبتلس_ريبورتينج_ريكورد` | `checkdmarc.smtp_tls_reporting.ParsedSMTPTLSReportingRecord` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_تشيك_سمتب_تلس_ريبورتينج` | `checkdmarc.smtp_tls_reporting.check_smtp_tls_reporting` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_سمتبتلس_ريبورتينج_تاج_قيمة` | `checkdmarc.smtp_tls_reporting.SMTPTLSReportingTagValue` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_سمتبتلس_ريبورتينج_تاج_قيمة_ويث_ديسكريبتيون` | `checkdmarc.smtp_tls_reporting.SMTPTLSReportingTagValueWithDescription` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_سمتبتلس_ريبورتينج_خطأ` | `checkdmarc.smtp_tls_reporting.SMTPTLSReportingError` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_سمتبتلس_ريبورتينج_ريكورد_نوت_فاوند` | `checkdmarc.smtp_tls_reporting.SMTPTLSReportingRecordNotFound` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_سمتبتلس_ريبورتينج_ريكورد_ين_ورونج_لوكاتيون` | `checkdmarc.smtp_tls_reporting.SMTPTLSReportingRecordInWrongLocation` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_سمتبتلس_ريبورتينج_سوكسيس` | `checkdmarc.smtp_tls_reporting.SMTPTLSReportingSuccess` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_سمتبتلس_ريبورتينج_سينتاكس_خطأ` | `checkdmarc.smtp_tls_reporting.SMTPTLSReportingSyntaxError` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_سمتبتلس_ريبورتينج_فيلور` | `checkdmarc.smtp_tls_reporting.SMTPTLSReportingFailure` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_سمتبتلس_ريبورتينج_كويري_نتيجة` | `checkdmarc.smtp_tls_reporting.SMTPTLSReportingQueryResult` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_كويري_سمتب_تلس_ريبورتينج_ريكورد` | `checkdmarc.smtp_tls_reporting.query_smtp_tls_reporting_record` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_مولتيبل_سمتبتلس_ريبورتينج_ريكوردس` | `checkdmarc.smtp_tls_reporting.MultipleSMTPTLSReportingRecords` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_ونريلاتيد_TXT_ريكورد_فاوند_عند_تلسربت` | `checkdmarc.smtp_tls_reporting.UnrelatedTXTRecordFoundAtTLSRPT` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_ينفاليد_سمتبتلس_ريبورتينج_تاج` | `checkdmarc.smtp_tls_reporting.InvalidSMTPTLSReportingTag` | دالة |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_ينفاليد_سمتبتلس_ريبورتينج_تاج_قيمة` | `checkdmarc.smtp_tls_reporting.InvalidSMTPTLSReportingTagValue` | دالة |
| `تشيكدمارك_سمتب_تيست_تلس` | `checkdmarc.smtp.test_tls` | دالة |
| `تشيكدمارك_سمتب_تيست_ستارتلس` | `checkdmarc.smtp.test_starttls` | دالة |
| `تشيكدمارك_سمتب_جلب_مكس_هوستس` | `checkdmarc.smtp.get_mx_hosts` | دالة |
| `تشيكدمارك_سو_SOA_ريكورد_خطأ` | `checkdmarc.soa.SOARecordError` | دالة |
| `تشيكدمارك_سو_SOA_ريكورد_سوكسيسفول` | `checkdmarc.soa.SOARecordSuccessful` | دالة |
| `تشيكدمارك_سو_بارس_سو_نص` | `checkdmarc.soa.parse_soa_string` | دالة |
| `تشيكدمارك_سو_بارسيد_SOA_ريكورد` | `checkdmarc.soa.ParsedSOARecord` | دالة |
| `تشيكدمارك_سو_تشيك_سو` | `checkdmarc.soa.check_soa` | دالة |
| `تشيكدمارك_سو_سو_رنام_إلى_يميل` | `checkdmarc.soa.soa_rname_to_email` | دالة |
| `تشيكدمارك_متا_ستس_SPF_ريكورد_فاوند_وهير_متاستس_ريكورد_شاولد_بي` | `checkdmarc.mta_sts.SPFRecordFoundWhereMTASTSRecordShouldBe` | دالة |
| `تشيكدمارك_متا_ستس_بارس_متا_ستس_بوليسي` | `checkdmarc.mta_sts.parse_mta_sts_policy` | دالة |
| `تشيكدمارك_متا_ستس_بارس_متا_ستس_ريكورد` | `checkdmarc.mta_sts.parse_mta_sts_record` | دالة |
| `تشيكدمارك_متا_ستس_بارسيد_متاستس_بوليسي` | `checkdmarc.mta_sts.ParsedMTASTSPolicy` | دالة |
| `تشيكدمارك_متا_ستس_بارسيد_متاستس_ريكورد` | `checkdmarc.mta_sts.ParsedMTASTSRecord` | دالة |
| `تشيكدمارك_متا_ستس_تشيك_متا_ستس` | `checkdmarc.mta_sts.check_mta_sts` | دالة |
| `تشيكدمارك_متا_ستس_دونلود_متا_ستس_بوليسي` | `checkdmarc.mta_sts.download_mta_sts_policy` | دالة |
| `تشيكدمارك_متا_ستس_دونلوديد_متاستس_بوليسي` | `checkdmarc.mta_sts.DownloadedMTASTSPolicy` | دالة |
| `تشيكدمارك_متا_ستس_كويري_متا_ستس_ريكورد` | `checkdmarc.mta_sts.query_mta_sts_record` | دالة |
| `تشيكدمارك_متا_ستس_متاستس_بوليسي_بارسينج_ريسولتس` | `checkdmarc.mta_sts.MTASTSPolicyParsingResults` | دالة |
| `تشيكدمارك_متا_ستس_متاستس_بوليسي_خطأ` | `checkdmarc.mta_sts.MTASTSPolicyError` | دالة |
| `تشيكدمارك_متا_ستس_متاستس_بوليسي_دونلود_خطأ` | `checkdmarc.mta_sts.MTASTSPolicyDownloadError` | دالة |
| `تشيكدمارك_متا_ستس_متاستس_بوليسي_سينتاكس_خطأ` | `checkdmarc.mta_sts.MTASTSPolicySyntaxError` | دالة |
| `تشيكدمارك_متا_ستس_متاستس_تشيك_سوكسيس` | `checkdmarc.mta_sts.MTASTSCheckSuccess` | دالة |
| `تشيكدمارك_متا_ستس_متاستس_تشيك_فيلور` | `checkdmarc.mta_sts.MTASTSCheckFailure` | دالة |
| `تشيكدمارك_متا_ستس_متاستس_خطأ` | `checkdmarc.mta_sts.MTASTSError` | دالة |
| `تشيكدمارك_متا_ستس_متاستس_ريكورد_سينتاكس_خطأ` | `checkdmarc.mta_sts.MTASTSRecordSyntaxError` | دالة |
| `تشيكدمارك_متا_ستس_متاستس_ريكورد_نوت_فاوند` | `checkdmarc.mta_sts.MTASTSRecordNotFound` | دالة |
| `تشيكدمارك_متا_ستس_متاستس_ريكورد_ين_ورونج_لوكاتيون` | `checkdmarc.mta_sts.MTASTSRecordInWrongLocation` | دالة |
| `تشيكدمارك_متا_ستس_متاستس_سوكسيس` | `checkdmarc.mta_sts.MTASTSSuccess` | دالة |
| `تشيكدمارك_متا_ستس_متاستس_فيلور` | `checkdmarc.mta_sts.MTASTSFailure` | دالة |
| `تشيكدمارك_متا_ستس_متاستس_كويري_نتيجة` | `checkdmarc.mta_sts.MTASTSQueryResult` | دالة |
| `تشيكدمارك_متا_ستس_مكس_ين_متا_ستس_باتيرنس` | `checkdmarc.mta_sts.mx_in_mta_sts_patterns` | دالة |
| `تشيكدمارك_متا_ستس_مولتيبل_متاستس_ريكوردس` | `checkdmarc.mta_sts.MultipleMTASTSRecords` | دالة |
| `تشيكدمارك_متا_ستس_ونريلاتيد_TXT_ريكورد_فاوند_عند_متاستس` | `checkdmarc.mta_sts.UnrelatedTXTRecordFoundAtMTASTS` | دالة |
| `تشيكدمارك_متا_ستس_ينفاليد_STS_تاج_قيمة` | `checkdmarc.mta_sts.InvalidSTSTagValue` | دالة |
| `تشيكدمارك_متا_ستس_ينفاليد_متاستس_تاج` | `checkdmarc.mta_sts.InvalidMTASTSTag` | دالة |
| `تشيكدمارك_وتيلس_DNS_استثناء` | `checkdmarc.utils.DNSException` | دالة |
| `تشيكدمارك_وتيلس_DNS_استثناء_نكسدومين` | `checkdmarc.utils.DNSExceptionNXDOMAIN` | دالة |
| `تشيكدمارك_وتيلس_MX_ريكورد` | `checkdmarc.utils.MXRecord` | دالة |
| `تشيكدمارك_وتيلس_MX_ريكورد_ضبط` | `checkdmarc.utils.MXRecordSet` | دالة |
| `تشيكدمارك_وتيلس_MX_هوست` | `checkdmarc.utils.MXHost` | دالة |
| `تشيكدمارك_وتيلس_جلب_أساس_دومين` | `checkdmarc.utils.get_base_domain` | دالة |
| `تشيكدمارك_وتيلس_جلب_ا_ريكوردس` | `checkdmarc.utils.get_a_records` | دالة |
| `تشيكدمارك_وتيلس_جلب_اعكس_دنس` | `checkdmarc.utils.get_reverse_dns` | دالة |
| `تشيكدمارك_وتيلس_جلب_تكست_ريكوردس` | `checkdmarc.utils.get_txt_records` | دالة |
| `تشيكدمارك_وتيلس_جلب_سو_ريكورد` | `checkdmarc.utils.get_soa_record` | دالة |
| `تشيكدمارك_وتيلس_جلب_مكس_ريكورد_ضبط` | `checkdmarc.utils.get_mx_record_set` | دالة |
| `تشيكدمارك_وتيلس_جلب_مكس_ريكوردس` | `checkdmarc.utils.get_mx_records` | دالة |
| `تشيكدمارك_وتيلس_جلب_ناميسيرفيرس` | `checkdmarc.utils.get_nameservers` | دالة |
| `تشيكدمارك_وتيلس_كويري_دنس` | `checkdmarc.utils.query_dns` | دالة |
| `تشيكدمارك_وتيلس_ناميسيرفير_نتيجة_خطأ` | `checkdmarc.utils.NameserverResultError` | دالة |
| `تشيكدمارك_وتيلس_ناميسيرفير_نتيجة_وك` | `checkdmarc.utils.NameserverResultOk` | دالة |
| `تشيكدمارك_وتيلس_نورماليز_دومين` | `checkdmarc.utils.normalize_domain` | دالة |
| `تشيكدمارك_افتراضي_DNS_MAX_ريتريس` | `checkdmarc.DEFAULT_DNS_MAX_RETRIES` | ثابت |
| `تشيكدمارك_افتراضي_DNS_مهلة` | `checkdmarc.DEFAULT_DNS_TIMEOUT` | ثابت |
| `تشيكدمارك_بيمي_BIMI_LPS_LOCAL_PART_REGEX` | `checkdmarc.bimi.BIMI_LPS_LOCAL_PART_REGEX` | ثابت |
| `تشيكدمارك_بيمي_BIMI_LPS_VALUE_REGEX` | `checkdmarc.bimi.BIMI_LPS_VALUE_REGEX` | ثابت |
| `تشيكدمارك_بيمي_BIMI_TAG_VALUE_REGEX_نص` | `checkdmarc.bimi.BIMI_TAG_VALUE_REGEX_STRING` | ثابت |
| `تشيكدمارك_بيمي_BIMI_فيرسيون_REGEX_نص` | `checkdmarc.bimi.BIMI_VERSION_REGEX_STRING` | ثابت |
| `تشيكدمارك_بيمي_USER_AGENT` | `checkdmarc.bimi.USER_AGENT` | ثابت |
| `تشيكدمارك_بيمي_WSP_REGEX` | `checkdmarc.bimi.WSP_REGEX` | ثابت |
| `تشيكدمارك_بيمي_افتراضي_DNS_MAX_ريتريس` | `checkdmarc.bimi.DEFAULT_DNS_MAX_RETRIES` | ثابت |
| `تشيكدمارك_بيمي_افتراضي_DNS_مهلة` | `checkdmarc.bimi.DEFAULT_DNS_TIMEOUT` | ثابت |
| `تشيكدمارك_بيمي_افتراضي_HTTP_مهلة` | `checkdmarc.bimi.DEFAULT_HTTP_TIMEOUT` | ثابت |
| `تشيكدمارك_بيمي_سينتاكس_ERROR_ماركير` | `checkdmarc.bimi.SYNTAX_ERROR_MARKER` | ثابت |
| `تشيكدمارك_دمارك_DMARC_TAG_VALUE_REGEX_نص` | `checkdmarc.dmarc.DMARC_TAG_VALUE_REGEX_STRING` | ثابت |
| `تشيكدمارك_دمارك_DMARC_سيباراتور_REGEX_نص` | `checkdmarc.dmarc.DMARC_SEPARATOR_REGEX_STRING` | ثابت |
| `تشيكدمارك_دمارك_DMARC_فيرسيون_REGEX_نص` | `checkdmarc.dmarc.DMARC_VERSION_REGEX_STRING` | ثابت |
| `تشيكدمارك_دمارك_WSP_REGEX` | `checkdmarc.dmarc.WSP_REGEX` | ثابت |
| `تشيكدمارك_دمارك_افتراضي_DNS_MAX_ريتريس` | `checkdmarc.dmarc.DEFAULT_DNS_MAX_RETRIES` | ثابت |
| `تشيكدمارك_دمارك_افتراضي_DNS_مهلة` | `checkdmarc.dmarc.DEFAULT_DNS_TIMEOUT` | ثابت |
| `تشيكدمارك_دمارك_سينتاكس_ERROR_ماركير` | `checkdmarc.dmarc.SYNTAX_ERROR_MARKER` | ثابت |
| `تشيكدمارك_دنسيك_افتراضي_DNS_مهلة` | `checkdmarc.dnssec.DEFAULT_DNS_TIMEOUT` | ثابت |
| `تشيكدمارك_دنسيك_دنسيك_CACHE_MAX_AGE_ثوانٍ` | `checkdmarc.dnssec.DNSSEC_CACHE_MAX_AGE_SECONDS` | ثابت |
| `تشيكدمارك_دنسيك_دنسيك_CACHE_MAX_LEN` | `checkdmarc.dnssec.DNSSEC_CACHE_MAX_LEN` | ثابت |
| `تشيكدمارك_سبف_AFTER_ALL_REGEX_نص` | `checkdmarc.spf.AFTER_ALL_REGEX_STRING` | ثابت |
| `تشيكدمارك_سبف_ATEXT` | `checkdmarc.spf.ATEXT` | ثابت |
| `تشيكدمارك_سبف_SPF_فيرسيون_TAG_REGEX_نص` | `checkdmarc.spf.SPF_VERSION_TAG_REGEX_STRING` | ثابت |
| `تشيكدمارك_سبف_SPF_ميتشانيسم_REGEX_نص` | `checkdmarc.spf.SPF_MECHANISM_REGEX_STRING` | ثابت |
| `تشيكدمارك_سبف_افتراضي_DNS_MAX_ريتريس` | `checkdmarc.spf.DEFAULT_DNS_MAX_RETRIES` | ثابت |
| `تشيكدمارك_سبف_افتراضي_DNS_مهلة` | `checkdmarc.spf.DEFAULT_DNS_TIMEOUT` | ثابت |
| `تشيكدمارك_سبف_سينتاكس_ERROR_ماركير` | `checkdmarc.spf.SYNTAX_ERROR_MARKER` | ثابت |
| `تشيكدمارك_سمتب_SMTP_CACHE_MAX_AGE_ثوانٍ` | `checkdmarc.smtp.SMTP_CACHE_MAX_AGE_SECONDS` | ثابت |
| `تشيكدمارك_سمتب_SMTP_CACHE_MAX_LEN` | `checkdmarc.smtp.SMTP_CACHE_MAX_LEN` | ثابت |
| `تشيكدمارك_سمتب_افتراضي_DNS_MAX_ريتريس` | `checkdmarc.smtp.DEFAULT_DNS_MAX_RETRIES` | ثابت |
| `تشيكدمارك_سمتب_افتراضي_DNS_مهلة` | `checkdmarc.smtp.DEFAULT_DNS_TIMEOUT` | ثابت |
| `تشيكدمارك_سمتب_افتراضي_SMTP_مهلة` | `checkdmarc.smtp.DEFAULT_SMTP_TIMEOUT` | ثابت |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_WSP_REGEX` | `checkdmarc.smtp_tls_reporting.WSP_REGEX` | ثابت |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_افتراضي_DNS_MAX_ريتريس` | `checkdmarc.smtp_tls_reporting.DEFAULT_DNS_MAX_RETRIES` | ثابت |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_افتراضي_DNS_مهلة` | `checkdmarc.smtp_tls_reporting.DEFAULT_DNS_TIMEOUT` | ثابت |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_تلسربت_HTTPS_REGEX_نص` | `checkdmarc.smtp_tls_reporting.TLSRPT_HTTPS_REGEX_STRING` | ثابت |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_تلسربت_ميلتو_REGEX_نص` | `checkdmarc.smtp_tls_reporting.TLSRPT_MAILTO_REGEX_STRING` | ثابت |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_سمتبتلسريبورتينج_FIELD_ديليميتير_REGEX_نص` | `checkdmarc.smtp_tls_reporting.SMTPTLSREPORTING_FIELD_DELIMITER_REGEX_STRING` | ثابت |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_سمتبتلسريبورتينج_TAG_VALUE_REGEX_نص` | `checkdmarc.smtp_tls_reporting.SMTPTLSREPORTING_TAG_VALUE_REGEX_STRING` | ثابت |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_سمتبتلسريبورتينج_URI_REGEX_نص` | `checkdmarc.smtp_tls_reporting.SMTPTLSREPORTING_URI_REGEX_STRING` | ثابت |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_سمتبتلسريبورتينج_فيرسيون_REGEX_نص` | `checkdmarc.smtp_tls_reporting.SMTPTLSREPORTING_VERSION_REGEX_STRING` | ثابت |
| `تشيكدمارك_سمتب_تلس_ريبورتينج_سينتاكس_ERROR_ماركير` | `checkdmarc.smtp_tls_reporting.SYNTAX_ERROR_MARKER` | ثابت |
| `تشيكدمارك_سو_U32_MAX` | `checkdmarc.soa.U32_MAX` | ثابت |
| `تشيكدمارك_سو_افتراضي_DNS_MAX_ريتريس` | `checkdmarc.soa.DEFAULT_DNS_MAX_RETRIES` | ثابت |
| `تشيكدمارك_سو_افتراضي_DNS_مهلة` | `checkdmarc.soa.DEFAULT_DNS_TIMEOUT` | ثابت |
| `تشيكدمارك_متا_ستس_MTA_STS_MX_REGEX_نص` | `checkdmarc.mta_sts.MTA_STS_MX_REGEX_STRING` | ثابت |
| `تشيكدمارك_متا_ستس_MTA_STS_TAG_VALUE_REGEX_نص` | `checkdmarc.mta_sts.MTA_STS_TAG_VALUE_REGEX_STRING` | ثابت |
| `تشيكدمارك_متا_ستس_MTA_STS_فيرسيون_REGEX_نص` | `checkdmarc.mta_sts.MTA_STS_VERSION_REGEX_STRING` | ثابت |
| `تشيكدمارك_متا_ستس_USER_AGENT` | `checkdmarc.mta_sts.USER_AGENT` | ثابت |
| `تشيكدمارك_متا_ستس_WSP_REGEX` | `checkdmarc.mta_sts.WSP_REGEX` | ثابت |
| `تشيكدمارك_متا_ستس_افتراضي_DNS_MAX_ريتريس` | `checkdmarc.mta_sts.DEFAULT_DNS_MAX_RETRIES` | ثابت |
| `تشيكدمارك_متا_ستس_افتراضي_DNS_مهلة` | `checkdmarc.mta_sts.DEFAULT_DNS_TIMEOUT` | ثابت |
| `تشيكدمارك_متا_ستس_افتراضي_HTTP_مهلة` | `checkdmarc.mta_sts.DEFAULT_HTTP_TIMEOUT` | ثابت |
| `تشيكدمارك_متا_ستس_سينتاكس_ERROR_ماركير` | `checkdmarc.mta_sts.SYNTAX_ERROR_MARKER` | ثابت |
| `تشيكدمارك_وتيلس_DNS_CACHE_MAX_AGE_ثوانٍ` | `checkdmarc.utils.DNS_CACHE_MAX_AGE_SECONDS` | ثابت |
| `تشيكدمارك_وتيلس_DNS_CACHE_MAX_LEN` | `checkdmarc.utils.DNS_CACHE_MAX_LEN` | ثابت |
| `تشيكدمارك_وتيلس_DNS_ناميسيرفير_فيلور_كولدون_ثوانٍ` | `checkdmarc.utils.DNS_NAMESERVER_FAILURE_COOLDOWN_SECONDS` | ثابت |
| `تشيكدمارك_وتيلس_HTTPS_REGEX` | `checkdmarc.utils.HTTPS_REGEX` | ثابت |
| `تشيكدمارك_وتيلس_WSP_REGEX` | `checkdmarc.utils.WSP_REGEX` | ثابت |
| `تشيكدمارك_وتيلس_افتراضي_DNS_MAX_ريتريس` | `checkdmarc.utils.DEFAULT_DNS_MAX_RETRIES` | ثابت |
| `تشيكدمارك_وتيلس_افتراضي_DNS_مهلة` | `checkdmarc.utils.DEFAULT_DNS_TIMEOUT` | ثابت |
| `تشيكدمارك_وتيلس_ميلتو_REGEX_نص` | `checkdmarc.utils.MAILTO_REGEX_STRING` | ثابت |
