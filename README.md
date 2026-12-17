<!-- SPDX-License-Identifier: Apache-2.0 -->

# android_manifest_milletlte

<a id="english"></a>
## English

Repo manifest for building Pixel Experience Plus on the Samsung Galaxy Tab 4 8.0 LTE (milletlte).

[العربية](#arabic)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

## Overview

This repository contains the `repo`-tool manifest for a Pixel Experience Plus (Android 11) source tree for `milletlte`. `default.xml` mirrors the upstream Pixel Experience Plus manifest and includes `snippets/milletlte.xml`, which pulls the Samsung device trees, the milletlte kernel, and the vendor repositories from `github.com/mohammed-abdelghani` on their `pe-11` branches, plus the hardware-support dependencies from the LineageOS mirrors. Each branch of this repository carries the matching upstream ROM manifest (`main` is the generic Android manifest; the other branches mirror their respective upstream manifests).

## Status and verification scope

- Verified in this repository: all XML files parse cleanly (`xml.dom.minidom`) and the milletlte projects are pinned to `refs/heads/pe-11`.
- Not verified: `repo init`/`repo sync` (the `repo` tool is not installed on the documentation machine), resolution of the upstream remotes at sync time, and any build. No hardware was attached.

## Features

- Pixel Experience Plus platform sources via the included snippet files (`snippets/remove.xml`; `snippets/pixel.xml`; `snippets/pixel-extras.xml`; `snippets/pixel-caf.xml`).
- Milletlte device set on `pe-11` branches: device trees, kernel, and vendor repositories.
- Hardware support dependencies (`msm8226-common`, `qcom-common`, `hardware/samsung`, `timekeep`) pinned to `refs/heads/lineage-18.1`, `refs/heads/pe-11`.

See [docs/01-architecture.md](docs/01-architecture.md) for the manifest structure.

## Architecture

```mermaid
flowchart LR
    RI["repo init -u this manifest -b pe-11"] --> ST["synced source tree<br/>(Pixel Experience Plus + device set)"]
    ST --> LG["lunch aosp_milletlte"]
    LG --> D["device/samsung/milletlte*"]
    LG --> K["kernel/milletlte"]
    LG --> V["vendor/samsung/milletlte*"]
```

## Devices

| Device (codename / model) | SoC | Architecture | DTS file (kernel repo) | defconfig (kernel repo) | UART / console | Storage | Build verified | Runtime verified | Hardware status |
| ------------------------- | --- | ------------ | ---------------------- | ----------------------- | -------------- | ------- | -------------- | ---------------- | --------------- |
| milletlte / SM-T335 (Tab 4 8.0 LTE) | Qualcomm MSM8226 (Snapdragon 400) | ARM | `arch/arm/boot/dts/msm8226/msm8926-sec-milletlte-r00.dts` | `arch/arm/configs/aosp_milletlte_defconfig` | Not documented | eMMC | No — sync not run | No | Not tested |

## Getting started

Requires the `repo` tool and `git`:

```bash
repo init -u https://github.com/mohammed-abdelghani/android_manifest_milletlte.git -b pe-11
repo sync -j$(nproc)
```

These commands were not executed in this environment (`repo` is not installed). After syncing, extract vendor blobs with `device/samsung/milletlte/extract-files.sh` and build the `aosp_milletlte` target per the [Android source build documentation](https://source.android.com/docs/setup/build/building).

## Repository layout

```
android_manifest_milletlte/
├── default.xml              # Pixel Experience Plus manifest + milletlte includes
├── snippets/
│   └── milletlte.xml        # milletlte device set
├── docs/                    # project documentation
└── scripts/                 # check-docs.sh tooling
```

## Customizing the manifest

Add or pin projects in `snippets/milletlte.xml`; keep the milletlte section grouped at the end of the include order. Use `groups=` attributes to control which projects sync for which build variant; `repo sync` honors them via `-g` flags or the default group set.

## Known limitations

- `repo sync` was not executed; the full tree set is large and requires substantial disk space.
- The hardware-support dependencies are only published on `lineage-17.1`/`lineage-18.1` branches upstream; they are pinned explicitly in `snippets/milletlte.xml`.
- Whether the resulting tree builds a bootable Pixel Experience Plus image for `milletlte` is unverified; the device trees derive from the LineageOS port.

## Safety and disclaimer

`repo sync` only writes inside the destination directory; it does not touch device hardware. Building and flashing images does — follow the warnings in the device repositories' documentation.

## Documentation index

| Document | Description |
| -------- | ----------- |
| [docs/01-architecture.md](docs/01-architecture.md) | Manifest structure: remotes, revisions, snippets, and the milletlte project set |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute changes and submit patches |
| [SECURITY.md](SECURITY.md) | How to report security issues |

## Contributing and security reporting

Contributions are submitted as pull requests to the GitHub repository (`github.com/mohammed-abdelghani/android_manifest_milletlte`). See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

The manifest XML files carry no license headers; this documentation is provided under Apache-2.0, consistent with the upstream Pixel Experience Plus manifest convention. The projects listed in the manifest carry their own licenses.

## Credits

Pixel Experience Plus for the base manifest structure and platform repositories; LineageOS for the base the port derives from; the milletlte device repositories for the device-specific projects.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

ملف manifest لأداة `repo` لبناء Pixel Experience Plus على Samsung Galaxy Tab 4 8.0 LTE (‏milletlte‏).

[English](#english)

## نظرة عامة

يحتوي هذا المستودع على ملف manifest لأداة `repo` لشجرة مصدر Pixel Experience Plus ‏(أندرويد 11)‏ الخاصة بـ `milletlte`. يعكس `default.xml` الـ manifest المنبع الخاص بـ Pixel Experience Plus ويضمّن `snippets/milletlte.xml` الذي يسحب أشجار أجهزة Samsung ومستودع نواة milletlte ومستودعات المورد من `github.com/mohammed-abdelghani` على فروع `pe-11`، بالإضافة إلى تبعيات دعم العتاد من مرايا LineageOS. ويحمل كل فرع من فروع هذا المستودع الـ manifest المنبع المطابق (‏فرع `main` هو الـ manifest العام لأندرويد؛ وباقي الفروع تعكس manifests المنبع الخاصة بها).

## حالة المشروع ونطاق التحقق

- تم التحقق في هذا المستودع: ملفات XML كلها تُحلَّل بنجاح (`xml.dom.minidom`)، ومشاريع milletlte مثبتة على `refs/heads/pe-11`.
- لم يتم التحقق من: `repo init`/`repo sync` (‏أداة `repo` غير مثبتة على جهاز التوثيق)، وحل devices المنبع وقت المزامنة، وأي بناء. لم يُوصَل عتاد.

## المزايا

- مصادر منصة Pixel Experience Plus عبر ملفات snippets المضمّنة (`snippets/remove.xml`; `snippets/pixel.xml`; `snippets/pixel-extras.xml`; `snippets/pixel-caf.xml`).
- مجموعة أجهزة milletlte على فروع `pe-11`: أشجار الأجهزة والنواة ومستودعات المورد.
- تبعيات دعم العتاد ‏(`msm8226-common` و`qcom-common` و`hardware/samsung` و`timekeep`) مثبتة على `refs/heads/lineage-18.1`, `refs/heads/pe-11`.

راجع [docs/01-architecture.md](docs/01-architecture.md) لهيكل الـ manifest.

## المعمارية

```
repo init -u <هذا المستودع> -b pe-11
        |
        v
+---------------------------+      +----------------------+
| شجرة مصدر متزامَنة        | ---> | lunch aosp_milletlte         |
| (Pixel Experience Plus + مجموعة الأجهزة) |      +----------+-----------+
+---------------------------+                 |
                        +---------------------+---------------------+
                        |                     |                     |
                 device/samsung/         kernel/milletlte     vendor/samsung/
                 milletlte*                                 milletlte*
```

## الأجهزة

| الجهاز (الاسم الرمزي / الطراز) | المعالج | المعمارية | ملف DTS (مستودع النواة) | defconfig (مستودع النواة) | UART / وحدة التحكم | التخزين | التحقق من البناء | التحقق من التشغيل | حالة العتاد الفعلي |
| ----------------------------- | ------ | --------- | ---------------------- | ------------------------ | ------------------ | ------- | ---------------- | ----------------- | ----------------- |
| milletlte / SM-T335 (‏Tab 4 8.0 LTE) | Qualcomm MSM8226 (Snapdragon 400) | ARM | `arch/arm/boot/dts/msm8226/msm8926-sec-milletlte-r00.dts` | `arch/arm/configs/aosp_milletlte_defconfig` | غير موثّق | eMMC | لا — المزامنة لم تُنفَّذ | لا | لم يُختبر |

## البدء السريع

تتطلب الأداة `repo` و`git`:

```bash
repo init -u https://github.com/mohammed-abdelghani/android_manifest_milletlte.git -b pe-11
repo sync -j$(nproc)
```

لم تُنفَّذ هذه الأوامر في هذه البيئة (`repo` غير مثبتة). وبعد المزامنة، استخرج blobs المورد عبر `device/samsung/milletlte/extract-files.sh` وابنِ هدف `aosp_milletlte` وفق [وثائق بناء مصدر أندرويد](https://source.android.com/docs/setup/build/building).

## هيكل المستودع

```
android_manifest_milletlte/
├── default.xml              # manifest الخاص بـ Pixel Experience Plus + تضمينات milletlte
├── snippets/
│   └── milletlte.xml        # مجموعة أجهزة milletlte
├── docs/                    # وثائق المشروع
└── scripts/                 # أدوات check-docs.sh
```

## تخصيص الـ manifest

أضف أو ثبّت المشاريع في `snippets/milletlte.xml`؛ وحافظ على تجميع قسم milletlte في نهاية ترتيب التضمين. واستخدم سمات `groups=` للتحكم في المشاريع التي تُزامَن لكل متغير بناء؛ فـ `repo sync` يحترمها عبر رايات `-g` أو مجموعة الحقول الافتراضية.

## القيود المعروفة

- لم تُنفَّذ `repo sync`؛ فمجموعة الأشجار كبيرة وتتطلب مساحة قرص كبيرة.
- تبعيات دعم العتاد منشورة على فروع `lineage-17.1`/`lineage-18.1` فقط في المنبع؛ وهي مثبتة صراحة في `snippets/milletlte.xml`.
- ما إذا كانت الشجرة الناتجة تبني صورة Pixel Experience Plus قابلة للإقلاع لـ `milletlte` غير متحقق؛ فالأشجار الجهازية مشتقة من منقول LineageOS.

## السلامة وإخلاء المسؤولية

`repo sync` تكتب فقط داخل مجلد الوجهة؛ ولا تمس عتاد الجهاز. أما البناء والفلاش فيفعلان — اتبع التحذيرات في وثائق مستودعات الجهاز.

## فهرس الوثائق

| الوثيقة | الوصف |
| ------- | ----- |
| [docs/01-architecture.md](docs/01-architecture.md) | هيكل الـ manifest: الأجهزة البعيدة والمراجعات والـ snippets ومجموعة مشاريع milletlte |
| [CONTRIBUTING.md](CONTRIBUTING.md) | كيفية المساهمة وإرسال التصحيحات |
| [SECURITY.md](SECURITY.md) | كيفية الإبلاغ عن الثغرات الأمنية |

## المساهمة والإبلاغ الأمني

تُقدَّم المساهمات كطلبات سحب إلى مستودع GitHub ‏(`github.com/mohammed-abdelghani/android_manifest_milletlte`). راجع [CONTRIBUTING.md](CONTRIBUTING.md) و[SECURITY.md](SECURITY.md).

## الترخيص

ملفات manifest بصيغة XML لا تحمل ترويسات ترخيص؛ وهذه الوثائق مقدمة بموجب Apache-2.0 اتساقًا مع اصطلاح manifest المنبع الخاص بـ Pixel Experience Plus. والمشاريع المدرجة في الـ manifest تحمل تراخيصها الخاصة.

## الاعتمادات

Pixel Experience Plus لهيكل الـ manifest الأساسي ومستودعات المنصة؛ وLineageOS للقاعدة التي يُشتق منها المنقول؛ ومستودعات أجهزة milletlte للمشاريع الخاصة بالجهاز.

</div>
