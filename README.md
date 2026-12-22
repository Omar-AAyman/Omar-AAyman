<p align="center">
  <img src="assets/header.svg" width="100%" alt="Omar Ayman, backend engineer in Riyadh. A calendar sheet reading 30 Sha'ban 1445 tears away to show 1 Ramadan 1445: Ar-PHP gave the wrong Hijri date for 11 March 2024, and Omar sent the fix." />
</p>

I find the bugs that only show up in Arabic, inside the PHP libraries everyone ships, and fix them at the source.

### Fixed upstream

| Library | What was broken | Fix |
| --- | --- | --- |
| [**mPDF**](https://github.com/mpdf/mpdf)<br><sub>104M installs</sub> | One Arabic word anywhere on a page sent every internal link to nowhere. Reported in 2018. | [![#2293](https://img.shields.io/github/pulls/detail/state/mpdf/mpdf/2293?label=%232293)](https://github.com/mpdf/mpdf/pull/2293) |
| [**Ar-PHP**](https://github.com/khaled-alshamaa/ar-php)<br><sub>4.3M installs</sub> | Two in three Hijri dates were a day off. At midnight, the first of Ramadan came out as 30 Sha'ban. Now checked against every day from 1420 to 1499 AH. | [![#98](https://img.shields.io/github/pulls/detail/state/khaled-alshamaa/ar-php/98?label=%2398)](https://github.com/khaled-alshamaa/ar-php/pull/98) |
| [**filament-hijri-picker**](https://github.com/mohamedsabil83/filament-hijri-picker) | The picker followed the tabular calendar, not Umm al-Qura: 8,269 failed checks over 14,976 days. Now none. | [![#42](https://img.shields.io/github/pulls/detail/state/mohamedsabil83/filament-hijri-picker/42?label=%2342)](https://github.com/mohamedsabil83/filament-hijri-picker/pull/42) |

### Built

**[laravel-egypt-validation](https://github.com/Omar-AAyman/laravel-egypt-validation)** [![Packagist](https://img.shields.io/packagist/v/omar-aayman/laravel-egypt-validation?label=packagist)](https://packagist.org/packages/omar-aayman/laravel-egypt-validation)<br>
Reads the birth date, governorate and gender out of an Egyptian national ID, and validates mobile and landline numbers, IBANs and tax numbers.

**[laravel-arabic-skills](https://github.com/Omar-AAyman/laravel-arabic-skills)**<br>
A Claude Code plugin that teaches the agent the details Arabic apps get wrong: Hijri dates, Arabic search, Saudi and Egyptian IDs. Every snippet in it runs in CI.

### Day job

Backend developer at Gap Cloud since August 2025, on a multi-tenant HR SaaS and the versioned API its mobile app runs on.

Open to Laravel backend roles in Riyadh or remote. Write to [omaraymn411@gmail.com](mailto:omaraymn411@gmail.com) or find me on [LinkedIn](https://www.linkedin.com/in/omar-ayman411).
