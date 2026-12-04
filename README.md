<div dir="rtl">

# نخلة موشن · Nakhla Motion

برنامج ويندوز يستخرج حركة الإنسان من فيديو عادي، ويطبّقها على شخصية ثلاثية الأبعاد، وتعدّلها، وتصدّرها لبرامج الأنيميشن ومحركات الألعاب (GLB وBVH وFBX). واجهة عربية وإنجليزية.

هذا المستودع للتحميل فقط: فيه ملفات الإصدارات، وما فيه كود المصدر.

![فيديو رقص والحركة نفسها على شخصية ثلاثية الأبعاد](docs/screenshots/demo.gif)

درس بالفيديو مع شرح بالعربي: [nakhla-motion-tutorial.mp4](https://github.com/mr-kateba/nakhla-motion-releases/releases/download/v0.2.1/nakhla-motion-tutorial.mp4) · [الدرس مكتوباً](https://mr-kateba.github.io/motion/)

![](docs/screenshots/studio.webp)
![](docs/screenshots/advanced.webp)
![](docs/screenshots/home.webp)

## التحميل

- آخر إصدار: [صفحة الإصدارات](https://github.com/mr-kateba/nakhla-motion-releases/releases/latest)
- الملف: `Nakhla-Motion-<الإصدار>-x64-setup.exe` (يثبّت للمستخدم الحالي، بدون صلاحيات مسؤول).
- تتأكد من الملف ببصمته في `SHA256SUMS.txt`.
- أو ثبّته من [نخلة](https://github.com/mr-kateba/blazma-launcher-releases/releases/latest) ويتحدّث لحاله.
- البرنامج يتحدّث من داخله: الإعدادات ← ابحث عن تحديث.

## المتطلبات

- ويندوز 10 أو 11، 64 بت.
- كرت شاشة **NVIDIA** (استخراج الحركة يحتاج CUDA).
- محرك الحركة ما يجي مع المثبّت: يُجهَّز عند أول تشغيل، ويحتاج حوالي **35 جيجابايت** من المساحة.

## التراخيص

- RGB MoCap: رخصة MIT.
- نماذج GEM-X وSOMA: حسب شروط NVIDIA الخاصة بها، وتوافق عليها قبل تنزيلها.
- الشخصيات والحركات من Quaternius: CC0.
- باقي التراخيص معروضة داخل البرنامج في صفحة «حول».

</div>

---

# Nakhla Motion

A Windows app that captures human motion from an ordinary video, puts it on a 3D character, lets you edit it,
and exports it for animation tools and game engines (GLB, BVH, FBX). Arabic and English interface.

This repository only hosts the release files. It contains no source code.

Demo: the GIF at the top (a 9-second dance clip and the extracted motion on a 3D character). Walkthrough video with Arabic captions: [nakhla-motion-tutorial.mp4](https://github.com/mr-kateba/nakhla-motion-releases/releases/download/v0.2.1/nakhla-motion-tutorial.mp4).

## Download

- Latest release: [Releases](https://github.com/mr-kateba/nakhla-motion-releases/releases/latest)
- File: `Nakhla-Motion-<version>-x64-setup.exe` (installs for the current user, no admin rights needed).
- Check the file against `SHA256SUMS.txt`.
- Or install it from the [Nakhla launcher](https://github.com/mr-kateba/blazma-launcher-releases/releases/latest), which keeps it up to date.
- The app updates itself: Settings → Check for updates.

## Requirements

- Windows 10 or 11, 64-bit.
- An **NVIDIA GPU** (motion capture needs CUDA).
- The motion engine is not in the installer: it is set up on first run and needs about **35 GB** of disk space.

## Licences

- RGB MoCap: MIT licence.
- GEM-X and SOMA models: under NVIDIA's own terms, which you accept before downloading them.
- Characters and animations by Quaternius: CC0.
- All other licences are shown in the app under About.
