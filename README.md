<p align="center">
  <img src="assets/header.svg" width="100%" alt="Omar Ayman, backend engineer in Riyadh, Laravel and PHP. I fix the bugs that only show up in Arabic, upstream, in PHP libraries with 108M+ installs. A diff shows Ar-PHP's date for 11 March 2024 corrected from 30 Sha'ban to 1 Ramadan." />
</p>

### Fixed upstream

| Library | Installs | What broke in Arabic | Pull request |
|---|--:|---|---|
| [mPDF](https://github.com/mpdf/mpdf) | 104M | One Arabic word on a page broke every internal link. Open since 2018. | [![mPDF #2293](https://img.shields.io/github/pulls/detail/state/mpdf/mpdf/2293?label=%232293&color=1F7A4D)](https://github.com/mpdf/mpdf/pull/2293) |
| [Ar-PHP](https://github.com/khaled-alshamaa/ar-php) | 4.3M | Two in three Hijri dates were a day off; Egyptian pound and two-dollar Arabic wording broke. | [![Ar-PHP #98](https://img.shields.io/github/pulls/detail/state/khaled-alshamaa/ar-php/98?label=%2398&color=1F7A4D)](https://github.com/khaled-alshamaa/ar-php/pull/98) [![Ar-PHP #99](https://img.shields.io/github/pulls/detail/state/khaled-alshamaa/ar-php/99?label=%2399&color=1F7A4D)](https://github.com/khaled-alshamaa/ar-php/pull/99) |
| [filament-hijri-picker](https://github.com/mohamedsabil83/filament-hijri-picker) | 7.6K | Followed the tabular calendar instead of Umm al-Qura: 8,269 wrong days. | [![hijri-picker #42](https://img.shields.io/github/pulls/detail/state/mohamedsabil83/filament-hijri-picker/42?label=%2342&color=1F7A4D)](https://github.com/mohamedsabil83/filament-hijri-picker/pull/42) |

### Built

- [**laravel-egypt-validation**](https://github.com/Omar-AAyman/laravel-egypt-validation): reads birth date, governorate and gender out of an Egyptian national ID, even one typed in Arabic digits.
- [**laravel-arabic-skills**](https://github.com/Omar-AAyman/laravel-arabic-skills): a Claude Code plugin for what agents get wrong in Arabic Laravel apps: Umm al-Qura dates, Arabic search, Saudi and Egyptian IDs.

### Now

Backend developer at Gap Cloud, building a multi-tenant HR SaaS and the API its mobile app runs on. Open to Laravel backend roles in Riyadh or remote: [omaraymn411@gmail.com](mailto:omaraymn411@gmail.com) or [LinkedIn](https://www.linkedin.com/in/omar-ayman411).
