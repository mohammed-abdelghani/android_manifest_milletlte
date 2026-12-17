<!-- SPDX-License-Identifier: Apache-2.0 -->

# Manifest structure — android_manifest_milletlte

<a id="english"></a>
## English

## Remotes (`default.xml`)

| Remote | Fetch URL | Review | Pinned revision |
| ------ | --------- | ------ | --------------- |
| `github` | `https://github.com/` | `review.lineageos.org` | per-project (default `refs/heads/lineage-17.1`) |
| `private` | `ssh://git@github.com` | — | default branch |
| `aosp` | `https://android.googlesource.com` | `android-review.googlesource.com` | `refs/tags/android-11.0.0_r46` |

The `<default>` element sets `revision="refs/heads/lineage-17.1"`, `remote="github"`, `sync-c="true"`, `sync-j="4"` — this mirrors the upstream Evolution X manifest convention; projects that need a different base override `revision` per project or in the included snippets.

## Includes and hooks

- `<include name="snippets/evox.xml" />` merges the Evolution X platform overrides.
- `<include name="snippets/lineage.xml" />` merges the LineageOS 18.1 base additions (Evolution X builds on the LineageOS 18.1 tree).
- `<include name="snippets/milletlte.xml" />` merges the milletlte device set (added by this project).
- `<repo-hooks in-project="platform/tools/repohooks" enabled-list="pre-upload" />` enables the upstream pre-upload hooks.

## Project groups

`default.xml` mixes AOSP projects (`remote="aosp"`), Evolution X GitHub/GitLab repositories (`remote="github"`/`evox"`, `name="Evolution-X/..."`), LineageOS mirror projects left in place from the upstream manifest, and Qualcomm CAF groups. `snippets/evox.xml` and `snippets/lineage.xml` override or extend platform paths; `snippets/milletlte.xml` adds the device set.

## Milletlte section (`snippets/milletlte.xml`)

| Path | Repository | Source |
| ---- | ---------- | ------ |
| `device/samsung/msm8226-common` | `LineageOS/android_device_samsung_msm8226-common` | LineageOS GitHub mirror, pinned `lineage-17.1` |
| `device/samsung/qcom-common` | `LineageOS/android_device_samsung_qcom-common` | LineageOS GitHub mirror, pinned `lineage-17.1` |
| `hardware/samsung` | `LineageOS/android_hardware_samsung` | LineageOS GitHub mirror, pinned `lineage-17.1` |
| `hardware/sony/timekeep` | `LineageOS/android_hardware_sony_timekeep` | LineageOS GitHub mirror, pinned `lineage-17.1` (IR/bluetooth protocol library used by the device trees) |
| `device/samsung/milletlte` | `android_device_samsung_milletlte` | this project's fork, pinned to the matching branch |
| `device/samsung/milletlte-common` | `android_device_samsung_milletlte-common` | this project's fork, pinned to the matching branch |
| `kernel` | `android_kernel_samsung_milletlte` | this project's fork, pinned to the matching branch |
| `vendor/samsung/milletlte` | `android_vendor_samsung_milletlte` | this project's fork, pinned to the matching branch |
| `vendor/samsung/milletlte-common` | `android_vendor_samsung_milletlte-common` | this project's fork, pinned to the matching branch |

## Sync behavior

`repo init -u <this repo> -b evox-10` checks out every project at the manifest's resolved revisions; `repo sync -j4` (per `sync-j`) fetches them. Projects with `clone-depth="1"` are shallow clones. `copyfile`/`linkfile` elements inside `<project>` create top-level links such as `build/envsetup.sh`.

## Verification performed

All four XML files were parsed successfully with Python's `xml.dom.minidom`. Project counts: `default.xml` contains 726 `<project>` entries, `snippets/evox.xml` 29, `snippets/lineage.xml` 145, and `snippets/milletlte.xml` 9.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

## الأجهزة البعيدة (`default.xml`)

| الجهاز البعيد | رابط الجلب | المراجعة المثبتة |
| ------------- | ---------- | --------------- |
| `github` | `https://github.com/` | لكل مشروع (‏الافتراضي `refs/heads/lineage-17.1`) |
| `private` | `ssh://git@github.com` | الفرع الافتراضي |
| `aosp` | `https://android.googlesource.com` | `refs/tags/android-11.0.0_r46` |

يضبط عنصر `<default>` القيم `revision="refs/heads/lineage-17.1"` و`remote="github"` و`sync-c="true"` و`sync-j="4"` — وهذا يعكس اصطلاح manifest الخاص بـ Evolution X في المنبع. وتحمل أسماء المشاريع بادئة org صراحةً مثل `mohammed-abdelghani/` أو `LineageOS/`.

## التضمينات والخطافات

- `<include name="snippets/evox.xml" />` يدمج تجاوزات منصة Evolution X.
- `<include name="snippets/lineage.xml" />` يدمج إضافات قاعدة LineageOS 18.1 (‏فبناء Evolution X يقوم على شجرة LineageOS 18.1).
- `<include name="snippets/milletlte.xml" />` يدمج مجموعة أجهزة milletlte (‏أضافها هذا المشروع).
- `<repo-hooks in-project="platform/tools/repohooks" enabled-list="pre-upload" />` يفعّل خطافات pre-upload المنبعية.

## مجموعات المشاريع

يمزج `default.xml` مشاريع AOSP (`remote="aosp"`) ومستودعات Evolution X على GitHub/GitLab (`remote="github"`/`evox"`، `name="Evolution-X/..."`) ومشاريع مرايا LineageOS المتبقية من manifest المنبع ومجموعات Qualcomm CAF. وتتجاوز `snippets/evox.xml` و`snippets/lineage.xml` مسارات المنصة أو توسّعها؛ وتضيف `snippets/milletlte.xml` مجموعة الأجهزة.

## قسم milletlte (`snippets/milletlte.xml`)

| المسار | المستودع | المصدر |
| ------ | -------- | ------ |
| `device/samsung/msm8226-common` | `LineageOS/android_device_samsung_msm8226-common` | مرآة LineageOS على GitHub، مثبتة على `lineage-17.1` |
| `device/samsung/qcom-common` | `LineageOS/android_device_samsung_qcom-common` | مرآة LineageOS على GitHub، مثبتة على `lineage-17.1` |
| `hardware/samsung` | `LineageOS/android_hardware_samsung` | مرآة LineageOS على GitHub، مثبتة على `lineage-17.1` |
| `hardware/sony/timekeep` | `LineageOS/android_hardware_sony_timekeep` | مرآة LineageOS على GitHub، مثبتة على `lineage-17.1` (‏مكتبة بروتوكول IR/بلوتوث تستخدمها أشجار الأجهزة) |
| `device/samsung/milletlte` | `android_device_samsung_milletlte` | فرع هذا المشروع المطابق |
| `device/samsung/milletlte-common` | `android_device_samsung_milletlte-common` | فرع هذا المشروع المطابق |
| `kernel` | `android_kernel_samsung_milletlte` | فرع هذا المشروع المطابق |
| `vendor/samsung/milletlte` | `android_vendor_samsung_milletlte` | فرع هذا المشروع المطابق |
| `vendor/samsung/milletlte-common` | `android_vendor_samsung_milletlte-common` | فرع هذا المشروع المطابق |

## سلوك المزامنة

`repo init -u <this repo> -b evox-10` يهيّئ كل مشروع عند المراجعات المحلولة في الـ manifest؛ و`repo sync -j4` (‏وفق `sync-j`) يجلبها. المشاريع ذات `clone-depth="1"` استنساخ سطحي. وعناصر `copyfile`/`linkfile` داخل `<project>` تنشئ روابط على المستوى الأعلى مثل `build/envsetup.sh`.

## التحقق المنفَّذ

حُلّت ملفات XML الأربعة بنجاح عبر `xml.dom.minidom` في Python. أعداد المشاريع: يحتوي `default.xml` على 726 مدخل `<project>`، و`snippets/evox.xml` على 29، و`snippets/lineage.xml` على 145، و`snippets/milletlte.xml` على 9.

</div>
