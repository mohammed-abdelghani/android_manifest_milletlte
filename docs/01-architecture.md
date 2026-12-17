<!-- SPDX-License-Identifier: Apache-2.0 -->

# Manifest structure — android_manifest_milletlte

<a id="english"></a>
## English

## Remotes (`default.xml`)

| Remote | Fetch URL | Review | Pinned revision |
| ------ | --------- | ------ | --------------- |
| `github` | `https://github.com/` | review.lineageos.org | — |
| `private` | `ssh://git@github.com` | — | — |
| `aosp` | `https://android.googlesource.com` | android-review.googlesource.com | refs/tags/android-11.0.0_r46 |

The `<default>` element sets `revision="refs/heads/lineage-18.1"`, `remote="github"`, `sync-c="true"`, `sync-j="4"`, mirroring the upstream LineageOS 18.1 manifest convention; projects that need a different base override `revision` per project or in the included snippets.

## Includes and hooks

- `<include name="snippets/lineage.xml" />`.
- `<include name="snippets/milletlte.xml" />`.
- `<repo-hooks in-project="platform/tools/repohooks" enabled-list="pre-upload" />` enables the upstream pre-upload hooks where present.

## Project groups

`default.xml` mixes AOSP projects (`remote="aosp"` where present), platform projects on the `github` remote, and vendor CAF groups; the included snippets add or override platform paths. `snippets/milletlte.xml` adds the milletlte device set.

## Milletlte section

| Path | Repository | Remote | Revision |
| ---- | ---------- | ------ | -------- |
| `device/samsung/msm8226-common` | `LineageOS/android_device_samsung_msm8226-common` | github | refs/heads/lineage-18.1 |
| `device/samsung/qcom-common` | `LineageOS/android_device_samsung_qcom-common` | github | refs/heads/lineage-18.1 |
| `hardware/samsung` | `LineageOS/android_hardware_samsung` | github | refs/heads/lineage-18.1 |
| `hardware/sony/timekeep` | `LineageOS/android_hardware_sony_timekeep` | github | refs/heads/lineage-18.1 |
| `device/samsung/milletlte` | `mohammed-abdelghani/android_device_samsung_milletlte` | github | refs/heads/lineage-18.1 |
| `device/samsung/milletlte-common` | `mohammed-abdelghani/android_device_samsung_milletlte-common` | github | refs/heads/lineage-18.1 |
| `kernel` | `mohammed-abdelghani/android_kernel_samsung_milletlte` | github | refs/heads/lineage-18.1 |
| `vendor/samsung/milletlte` | `mohammed-abdelghani/android_vendor_samsung_milletlte` | github | refs/heads/lineage-18.1 |
| `vendor/samsung/milletlte-common` | `mohammed-abdelghani/android_vendor_samsung_milletlte-common` | github | refs/heads/lineage-18.1 |

## Sync behavior

`repo init -u <this repo> -b lineage-18.1` checks out every project at the manifest's resolved revisions; `repo sync -j4` fetches them. Projects with `clone-depth="1"` are shallow clones. `copyfile`/`linkfile` elements inside `<project>` create top-level links such as `build/envsetup.sh`.

## Verification performed

All XML files were parsed successfully with Python's `xml.dom.minidom`. Project counts: `default.xml` contains 735 `<project>` entries; `snippets/lineage.xml` 145, `snippets/milletlte.xml` 9 respectively.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

## الأجهزة البعيدة (`default.xml`)

| الجهاز البعيد | رابط الجلب | المراجعة |
| ------------- | ---------- | -------- |
| `github` | `https://github.com/` | — |
| `private` | `ssh://git@github.com` | — |
| `aosp` | `https://android.googlesource.com` | refs/tags/android-11.0.0_r46 |

يضبط عنصر `<default>` القيم `revision="refs/heads/lineage-18.1"` و`remote="github"` و`sync-c="true"` و`sync-j="4"`، معكوسًا اصطلاح manifest المنبع الخاص بـ LineageOS 18.1؛ فالمشاريع التي تحتاج قاعدة مختلفة تتجاوز `revision` لكل مشروع أو في الـ snippets المضمّنة.

## التضمينات والخطافات

- `<include name="snippets/lineage.xml" />`.
- `<include name="snippets/milletlte.xml" />`.
- `<repo-hooks in-project="platform/tools/repohooks" enabled-list="pre-upload" />` يفعّل خطافات pre-upload المنبعية حيثما وُجدت.

## مجموعات المشاريع

يمزج `default.xml` مشاريع AOSP ‏(`remote="aosp"` حيثما وُجد) ومشاريع المنصة على جهاز `github` ومجموعات CAF للبائعين؛ وتضيف الـ snippets المضمّنة مسارات المنصة أو تتجاوزها. وتضيف `snippets/milletlte.xml` مجموعة أجهزة milletlte.

## قسم milletlte

| المسار | المستودع | الجهاز البعيد | المراجعة |
| ------ | -------- | ------------- | -------- |
| `device/samsung/msm8226-common` | `LineageOS/android_device_samsung_msm8226-common` | github | refs/heads/lineage-18.1 |
| `device/samsung/qcom-common` | `LineageOS/android_device_samsung_qcom-common` | github | refs/heads/lineage-18.1 |
| `hardware/samsung` | `LineageOS/android_hardware_samsung` | github | refs/heads/lineage-18.1 |
| `hardware/sony/timekeep` | `LineageOS/android_hardware_sony_timekeep` | github | refs/heads/lineage-18.1 |
| `device/samsung/milletlte` | `mohammed-abdelghani/android_device_samsung_milletlte` | github | refs/heads/lineage-18.1 |
| `device/samsung/milletlte-common` | `mohammed-abdelghani/android_device_samsung_milletlte-common` | github | refs/heads/lineage-18.1 |
| `kernel` | `mohammed-abdelghani/android_kernel_samsung_milletlte` | github | refs/heads/lineage-18.1 |
| `vendor/samsung/milletlte` | `mohammed-abdelghani/android_vendor_samsung_milletlte` | github | refs/heads/lineage-18.1 |
| `vendor/samsung/milletlte-common` | `mohammed-abdelghani/android_vendor_samsung_milletlte-common` | github | refs/heads/lineage-18.1 |

## سلوك المزامنة

`repo init -u <هذا المستودع> -b lineage-18.1` يهيّئ كل مشروع عند المراجعات المحلولة في الـ manifest؛ و`repo sync -j4` يجلبها. المشاريع ذات `clone-depth="1"` استنساخ سطحي. وعناصر `copyfile`/`linkfile` داخل `<project>` تنشئ روابط على المستوى الأعلى مثل `build/envsetup.sh`.

## التحقق المنفَّذ

حُلّت ملفات XML كلها بنجاح عبر `xml.dom.minidom` في Python. أعداد المشاريع: يحتوي `default.xml` على 735 مدخل `<project>`؛ `snippets/lineage.xml` 145، `snippets/milletlte.xml` 9 على التوالي.

</div>
