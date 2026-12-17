<!-- SPDX-License-Identifier: Apache-2.0 -->

# Manifest structure — android_manifest_milletlte

<a id="english"></a>
## English

## Remotes (`default.xml`)

| Remote | Fetch URL | Review | Pinned revision |
| ------ | --------- | ------ | --------------- |
| `github` | `..` | review.lineageos.org | — |
| `private` | `ssh://git@github.com` | — | — |
| `aosp` | `https://android.googlesource.com` | android-review.googlesource.com | refs/tags/android-11.0.0_r46 |
| `crdroid` | `https://github.com/` | — | refs/heads/11.0 |
| `crdroid-gitlab` | `https://gitlab.com/` | — | refs/heads/11.0 |
| `los` | `https://github.com/` | — | — |

The `<default>` element sets `revision="refs/heads/lineage-18.1"`, `remote="github"`, `sync-c="true"`, `sync-j="4"`, mirroring the upstream crDroid 11 manifest convention; projects that need a different base override `revision` per project or in the included snippets.

## Includes and hooks

- `<include name="snippets/crdroid.xml" />`.
- `<include name="snippets/lineage.xml" />`.
- `<include name="snippets/milletlte.xml" />`.
- `<repo-hooks in-project="platform/tools/repohooks" enabled-list="pre-upload" />` enables the upstream pre-upload hooks where present.

## Project groups

`default.xml` mixes AOSP projects (`remote="aosp"` where present), platform projects on the `github` remote, and vendor CAF groups; the included snippets add or override platform paths. `snippets/milletlte.xml` adds the milletlte device set.

## Milletlte section

| Path | Repository | Remote | Revision |
| ---- | ---------- | ------ | -------- |
| `device/samsung/msm8226-common` | `LineageOS/android_device_samsung_msm8226-common` | los | refs/heads/lineage-18.1 |
| `device/samsung/qcom-common` | `LineageOS/android_device_samsung_qcom-common` | los | refs/heads/lineage-18.1 |
| `hardware/samsung` | `LineageOS/android_hardware_samsung` | los | refs/heads/lineage-18.1 |
| `hardware/sony/timekeep` | `LineageOS/android_hardware_sony_timekeep` | los | refs/heads/lineage-18.1 |
| `device/samsung/milletlte` | `android_device_samsung_milletlte` | — | refs/heads/crdroid-11 |
| `device/samsung/milletlte-common` | `android_device_samsung_milletlte-common` | — | refs/heads/crdroid-11 |
| `kernel` | `android_kernel_samsung_milletlte` | — | refs/heads/crdroid-11 |
| `vendor/samsung/milletlte` | `android_vendor_samsung_milletlte` | — | refs/heads/crdroid-11 |
| `vendor/samsung/milletlte-common` | `android_vendor_samsung_milletlte-common` | — | refs/heads/crdroid-11 |

## Sync behavior

`repo init -u <this repo> -b crdroid-11` checks out every project at the manifest's resolved revisions; `repo sync -j4` fetches them. Projects with `clone-depth="1"` are shallow clones. `copyfile`/`linkfile` elements inside `<project>` create top-level links such as `build/envsetup.sh`.

## Verification performed

All XML files were parsed successfully with Python's `xml.dom.minidom`. Project counts: `default.xml` contains 663 `<project>` entries; `snippets/crdroid.xml` 104, `snippets/lineage.xml` 104, `snippets/milletlte.xml` 9 respectively.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

## الأجهزة البعيدة (`default.xml`)

| الجهاز البعيد | رابط الجلب | المراجعة |
| ------------- | ---------- | -------- |
| `github` | `..` | — |
| `private` | `ssh://git@github.com` | — |
| `aosp` | `https://android.googlesource.com` | refs/tags/android-11.0.0_r46 |
| `crdroid` | `https://github.com/` | refs/heads/11.0 |
| `crdroid-gitlab` | `https://gitlab.com/` | refs/heads/11.0 |
| `los` | `https://github.com/` | — |

يضبط عنصر `<default>` القيم `revision="refs/heads/lineage-18.1"` و`remote="github"` و`sync-c="true"` و`sync-j="4"`، معكوسًا اصطلاح manifest المنبع الخاص بـ crDroid 11؛ فالمشاريع التي تحتاج قاعدة مختلفة تتجاوز `revision` لكل مشروع أو في الـ snippets المضمّنة.

## التضمينات والخطافات

- `<include name="snippets/crdroid.xml" />`.
- `<include name="snippets/lineage.xml" />`.
- `<include name="snippets/milletlte.xml" />`.
- `<repo-hooks in-project="platform/tools/repohooks" enabled-list="pre-upload" />` يفعّل خطافات pre-upload المنبعية حيثما وُجدت.

## مجموعات المشاريع

يمزج `default.xml` مشاريع AOSP ‏(`remote="aosp"` حيثما وُجد) ومشاريع المنصة على جهاز `github` ومجموعات CAF للبائعين؛ وتضيف الـ snippets المضمّنة مسارات المنصة أو تتجاوزها. وتضيف `snippets/milletlte.xml` مجموعة أجهزة milletlte.

## قسم milletlte

| المسار | المستودع | الجهاز البعيد | المراجعة |
| ------ | -------- | ------------- | -------- |
| `device/samsung/msm8226-common` | `LineageOS/android_device_samsung_msm8226-common` | los | refs/heads/lineage-18.1 |
| `device/samsung/qcom-common` | `LineageOS/android_device_samsung_qcom-common` | los | refs/heads/lineage-18.1 |
| `hardware/samsung` | `LineageOS/android_hardware_samsung` | los | refs/heads/lineage-18.1 |
| `hardware/sony/timekeep` | `LineageOS/android_hardware_sony_timekeep` | los | refs/heads/lineage-18.1 |
| `device/samsung/milletlte` | `android_device_samsung_milletlte` | — | refs/heads/crdroid-11 |
| `device/samsung/milletlte-common` | `android_device_samsung_milletlte-common` | — | refs/heads/crdroid-11 |
| `kernel` | `android_kernel_samsung_milletlte` | — | refs/heads/crdroid-11 |
| `vendor/samsung/milletlte` | `android_vendor_samsung_milletlte` | — | refs/heads/crdroid-11 |
| `vendor/samsung/milletlte-common` | `android_vendor_samsung_milletlte-common` | — | refs/heads/crdroid-11 |

## سلوك المزامنة

`repo init -u <هذا المستودع> -b crdroid-11` يهيّئ كل مشروع عند المراجعات المحلولة في الـ manifest؛ و`repo sync -j4` يجلبها. المشاريع ذات `clone-depth="1"` استنساخ سطحي. وعناصر `copyfile`/`linkfile` داخل `<project>` تنشئ روابط على المستوى الأعلى مثل `build/envsetup.sh`.

## التحقق المنفَّذ

حُلّت ملفات XML كلها بنجاح عبر `xml.dom.minidom` في Python. أعداد المشاريع: يحتوي `default.xml` على 663 مدخل `<project>`؛ `snippets/crdroid.xml` 104، `snippets/lineage.xml` 104، `snippets/milletlte.xml` 9 على التوالي.

</div>
