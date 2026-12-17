<!-- SPDX-License-Identifier: Apache-2.0 -->

# Manifest structure — android_manifest_milletlte

<a id="english"></a>
## English

## Remotes (`default.xml`)

| Remote | Fetch URL | Review | Pinned revision |
| ------ | --------- | ------ | --------------- |
| `aosp` | `https://android.googlesource.com/` | https://android-review.googlesource.com/ | — |
| `github` | `https://github.com/` | — | — |
| `gitlab` | `https://gitlab.com/` | — | — |
| `arrow` | `https://github.com/ArrowOS` | https://review.arrowos.net/ | refs/heads/arrow-11.0 |
| `arrow-10.0` | `https://github.com/ArrowOS` | https://review.arrowos.net/ | refs/heads/arrow-10.0 |
| `ArrowOS-Devices` | `https://github.com/ArrowOS-Devices` | https://review.arrowos.net/ | refs/heads/arrow-11.0 |
| `arrow-gitlab` | `https://gitlab.com/arrowos-project` | https://review.arrowos.net/ | refs/heads/arrow-11.0 |

The `<default>` element sets `revision="refs/tags/android-11.0.0_r46"`, `remote="aosp"`, `sync-c="true"`, `sync-j="4"`, mirroring the upstream ArrowOS 11 manifest convention; projects that need a different base override `revision` per project or in the included snippets.

## Includes and hooks

- `<include name="remove.xml" />`.
- `<include name="arrow.xml" />`.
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
| `device/samsung/milletlte` | `mohammed-abdelghani/android_device_samsung_milletlte` | github | refs/heads/arrowos-11 |
| `device/samsung/milletlte-common` | `mohammed-abdelghani/android_device_samsung_milletlte-common` | github | refs/heads/arrowos-11 |
| `kernel` | `mohammed-abdelghani/android_kernel_samsung_milletlte` | github | refs/heads/arrowos-11 |
| `vendor/samsung/milletlte` | `mohammed-abdelghani/android_vendor_samsung_milletlte` | github | refs/heads/arrowos-11 |
| `vendor/samsung/milletlte-common` | `mohammed-abdelghani/android_vendor_samsung_milletlte-common` | github | refs/heads/arrowos-11 |

## Sync behavior

`repo init -u <this repo> -b arrowos-11` checks out every project at the manifest's resolved revisions; `repo sync -j4` fetches them. Projects with `clone-depth="1"` are shallow clones. `copyfile`/`linkfile` elements inside `<project>` create top-level links such as `build/envsetup.sh`.

## Verification performed

All XML files were parsed successfully with Python's `xml.dom.minidom`. Project counts: `default.xml` contains 791 `<project>` entries; `arrow.xml` 193, `remove.xml` 0, `snippets/milletlte.xml` 9 respectively.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

## الأجهزة البعيدة (`default.xml`)

| الجهاز البعيد | رابط الجلب | المراجعة |
| ------------- | ---------- | -------- |
| `aosp` | `https://android.googlesource.com/` | — |
| `github` | `https://github.com/` | — |
| `gitlab` | `https://gitlab.com/` | — |
| `arrow` | `https://github.com/ArrowOS` | refs/heads/arrow-11.0 |
| `arrow-10.0` | `https://github.com/ArrowOS` | refs/heads/arrow-10.0 |
| `ArrowOS-Devices` | `https://github.com/ArrowOS-Devices` | refs/heads/arrow-11.0 |
| `arrow-gitlab` | `https://gitlab.com/arrowos-project` | refs/heads/arrow-11.0 |

يضبط عنصر `<default>` القيم `revision="refs/tags/android-11.0.0_r46"` و`remote="aosp"` و`sync-c="true"` و`sync-j="4"`، معكوسًا اصطلاح manifest المنبع الخاص بـ ArrowOS 11؛ فالمشاريع التي تحتاج قاعدة مختلفة تتجاوز `revision` لكل مشروع أو في الـ snippets المضمّنة.

## التضمينات والخطافات

- `<include name="remove.xml" />`.
- `<include name="arrow.xml" />`.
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
| `device/samsung/milletlte` | `mohammed-abdelghani/android_device_samsung_milletlte` | github | refs/heads/arrowos-11 |
| `device/samsung/milletlte-common` | `mohammed-abdelghani/android_device_samsung_milletlte-common` | github | refs/heads/arrowos-11 |
| `kernel` | `mohammed-abdelghani/android_kernel_samsung_milletlte` | github | refs/heads/arrowos-11 |
| `vendor/samsung/milletlte` | `mohammed-abdelghani/android_vendor_samsung_milletlte` | github | refs/heads/arrowos-11 |
| `vendor/samsung/milletlte-common` | `mohammed-abdelghani/android_vendor_samsung_milletlte-common` | github | refs/heads/arrowos-11 |

## سلوك المزامنة

`repo init -u <هذا المستودع> -b arrowos-11` يهيّئ كل مشروع عند المراجعات المحلولة في الـ manifest؛ و`repo sync -j4` يجلبها. المشاريع ذات `clone-depth="1"` استنساخ سطحي. وعناصر `copyfile`/`linkfile` داخل `<project>` تنشئ روابط على المستوى الأعلى مثل `build/envsetup.sh`.

## التحقق المنفَّذ

حُلّت ملفات XML كلها بنجاح عبر `xml.dom.minidom` في Python. أعداد المشاريع: يحتوي `default.xml` على 791 مدخل `<project>`؛ `arrow.xml` 193، `remove.xml` 0، `snippets/milletlte.xml` 9 على التوالي.

</div>
