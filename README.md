<img src="images/xraccessibility-project-banner.png" alt="The XRAccessibility Project by the XR Association and XR Access">

# The XRAccessibility Project

## Project Overview

The XRAccessibility Project is a central place to find resources for making extended reality (XR) accessible: virtual, augmented and mixed reality. It was started by the [XR Association](https://xra.org/) and [XR Access](https://xraccess.org) for developers, who told us they struggled to find accessible code snippets. It now also gathers guidelines, research and examples for designers and anyone else building or choosing XR. It is now maintained by Dylan Fox.

If you can't find what you're looking for or don't know where to start, ask in the [Emerging Technology Accessibility Discord](https://tinyurl.com/eta-discord).

### Contributions Welcome

The XRAccessibility Project is **open source**. If you know of resources that others could benefit from, please share them! [Suggest a resource or report a broken link](https://github.com/XRAccessibility/xraccessibility.github.io/issues/new/choose) by filing an issue, or open a pull request that edits this page. Please describe resources in your own words instead of pasting an abstract. Contributions are shared under this project's [license](#license).

> [!NOTE]
>
> Submissions should preferably include a video demonstration and/or a text walk-through, so that potential users don't have to deploy a solution to understand what it does. Suggestions will be reviewed on the basis of clarity, functionality, and usefulness.

If you're interested in joining ongoing discussions around XR accessibility, consider joining the [MSF Accessibility in the Metaverse Working Group](https://metaverse-standards.org/domain-groups/accessibility-in-the-metaverse/) or the [Emerging Technology Accessibility Discord](https://tinyurl.com/eta-discord).

### Latest Additions

* **12/11/26:** Added the [Android XR](#android-xr) section and Meta's accessibility checks for its store. Linked the MSF guidelines website and demos. Moved the page's images into this repository so they no longer depend on Imgur. Removed entries that were no longer maintained or weren't about accessibility, fixed the link to Epic's accessible design course, and noted when older toolkits were last updated. Replaced two looping animations with still images that link to the animations.
* **11/23/26:** Added the [Meta Quest](#meta-quest) section, Unity's accessibility module, Android's accessibility guide and an archived copy of the XRA Developers Guide. Corrected descriptions that no longer matched their pages, sourced the status of retired platforms, and removed general links that weren't about accessibility. Clarified the [license](#license).
* **11/20/26:** Cleaned up the page. Fixed broken and moved links, removed duplicates, added [Resources for Designers](#resources-for-designers), marked retired platforms and tools, and set up a monthly automatic link check.
* **12/22/25:** Added a number of resources, including the [Research](#research) section, and updated the page following the [XR Access Hibernation](https://xraccess.org/hibernation/) announcement.
* **3/24/25:** Added the [Unreal Engine Accessibility Toolkit](https://www.fab.com/listings/86b3b74f-7d8c-4ce3-9803-5d692ff124a4).
* **2/19/25:** Added the [VR Accessibility SDK (Vision)](https://github.com/JustinMorera/VR-Accessibility-SDK).
* **1/16/25:** Added [A11YTK](https://github.com/A11YTK), [Getting Started With Accessibility: Adding Subtitles](https://developer.vive.com/resources/accessibilty/tutorials/getting-started-with-accessibility-adding-subtitles/), [GingerVR](https://ieeexplore.ieee.org/document/9090447), [InteractML](https://interactml.com/) and the [Dagstuhl 2024 Zotero](https://www.zotero.org/groups/5654291/accessiblexr-dagstuhl2024) library.

---

### Table of Contents

1. [**General Resources to Help You Get Started**](#general-resources-to-help-you-get-started)
2. [**Resources for Designers**](#resources-for-designers)
3. [**Additional Accessibility Guidelines**](#additional-accessibility-guidelines)
4. [**Research**](#research)
5. [**W3C Standards**](#w3c-standards)
6. [**Platform-specific Solutions**](#platform-specific-solutions)
7. [**Developer Communities**](#developer-communities)
8. [**Resources for Disabled Developers**](#resources-for-disabled-developers)
9. [**User Testing Resources**](#user-testing-resources)
10. [**Miscellaneous Resources**](#miscellaneous-resources)

---

## General Resources to Help You Get Started

<br />

<a href="https://xra.org/research/xra-developers-guide-accessibility-and-inclusive-design/"><img src="images/xra-developers-guide.jpg" width="240" align="left" alt="XR Association Developers Guide"></a>[XRA’s Developers Guide, Chapter Three](https://xra.org/research/xra-developers-guide-accessibility-and-inclusive-design/)

Chapter Three is an update to XRA’s Developers Guide, a starter guide for developers designing reality-expanding experiences. This standalone update, “Accessibility & Inclusive Design in Immersive Experiences,” offers a set of industry-backed best practices for developing accessible platforms that enhance experiences for all users, not just those with disabilities. If the link stops working, see this [archived PDF of Chapter Three from 2020](https://web.archive.org/web/20201101021421/https://xra.org/wp-content/uploads/2020/10/XRA_Developers-Guide_Chapter-3_Web_v3.pdf).

<br />

<a href="https://docs.google.com/document/d/1wRHflVnJhRqZh6IvVAbWZGm0qXrkcJ2RxdRNaQjsMdY/edit?usp=sharing"><img src="https://metaverse-standards.org/wp-content/uploads/accessibility-in-the-metaverse-banner.webp" width="240" align="left" alt="Accessibility in the Metaverse Working Group"></a>[MSF XR Accessibility Guidelines](https://docs.google.com/document/d/1wRHflVnJhRqZh6IvVAbWZGm0qXrkcJ2RxdRNaQjsMdY/edit?usp=sharing)

The Metaverse Standards Forum (MSF) Accessibility in the Metaverse Working Group is writing testable accessibility criteria for XR, with examples from real applications, so that XR apps can be audited and creators know what to aim for. The link above goes to the working document, which anyone can comment on. The [guidelines website](https://xr-accessibility.metaverse-standards.org/) is still being built, but it has draft interactive demos of some criteria, such as [Spatial Captions](https://xr-accessibility.metaverse-standards.org/demos/spatial-captions/). See also the [working group's page](https://metaverse-standards.org/domain-groups/accessibility-in-the-metaverse/).

<br />

<a href="https://web.archive.org/web/20241130052418/https://www.peatworks.org/inclusive-xr-toolkit/"><img src="images/peat-inclusive-xr.jpg" width="240" align="left" alt="PEAT - Inclusive XR in the Workforce"></a>[PEAT - Inclusive XR in the Workforce](https://web.archive.org/web/20241204185424/https://www.peatworks.org/futureofwork/xr/inclusiveworkplacexr/)

This resource will help anyone who wants to use immersive technologies in the workplace. Each section will help organizations to ensure the immersive technologies they adopt are accessible for all. (Note: This resource has been removed by the Department of Labor for unspecified reasons. The links point to archived copies on the Wayback Machine.)

<br /><br />

<a href="https://xraccess.org/resources/"><img src="images/xr-access-resources.jpg" alt="XR Access Resources page" width="240" align="left"></a>[XR Access Resources](https://xraccess.org/resources/)

The XR Access Initiative, whose mission is to modernize, innovate, and expand XR technologies, products, content and assistive technologies by promoting inclusive design in a diverse community, has put together a list of resources representing a sample of other accessible XR projects, and resources to help ensure that XR is accessible to all. You can also view the [XR Access video library](https://www.youtube.com/channel/UC8VMhtn5L4ppRdyICbKvyXw) for a rich compilation of accessibility seminars and deep dives, and the [XR Access Symposium Reports](https://drive.google.com/drive/folders/1I8MPYaGaSfAHTWSnnFSr0YLuPbksYW7w?usp=sharing) for summaries of the Symposia.

<br />

<a href="https://www.youtube.com/channel/UCqhCc1b6Cq69eg-iYeVKOog"><img src="images/a11yvr-youtube.jpg" alt="A11yVR YouTube" width="240" align="left"></a>[A11yVR on YouTube](https://www.youtube.com/channel/UCqhCc1b6Cq69eg-iYeVKOog)

This channel is a compilation of video presentations and recordings of meetups where people discuss accessibility in technology for people with disabilities that apply to XR/VR/AR.

<br /><br /><br />

## Resources for Designers

New to accessible XR design? Start with these. Each one is also listed elsewhere on this page.

1. [Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/) - A reference for inclusive game design that is flexible enough to apply to XR.
2. [MSF XR Accessibility Guidelines](https://docs.google.com/document/d/1wRHflVnJhRqZh6IvVAbWZGm0qXrkcJ2RxdRNaQjsMdY/edit?usp=sharing) - Testable criteria written specifically for XR, with real-world examples.
3. [Meta - Designing Accessible VR](https://developers.meta.com/vr/design/accessibility/) - Guidance on input, captions, hearing and mobility controls, contrast, text size, screen readers and testing.
4. [Understanding Function to Design for Disabilities](https://learn.microsoft.com/en-us/surface/inclusive-tech-lab/understanding-function-to-design-for-disabilities) - Explains the abilities a design asks of people, so you can spot barriers early.
5. [Barriers Browser](https://www.bbc.co.uk/accessibility/forproducts/xr/barriers) - The BBC's catalog of motor and cognitive barriers in VR.
6. [The Design of Virtual And Augmented Reality - Designing for Accessibility](https://aliheston.gitbook.io/the-design-of-virtual-and-augmented-reality/the-foundations-of-vr-and-ar/designing-for-accessibility) - A readable summary of accessible XR design by Alexandria Heston.
7. [The Locomotion Vault](https://locomotionvault.github.io/) - Compare VR movement methods, including by accessibility.
8. [Recommendations for Accessible Captions in 360 Degree Video](https://www.w3.org/community/reports/immersive-captions/CG-FINAL-360-captions-20240412/) - How to place, style and identify speakers in immersive captions.
9. [The Last of Us Part II Accessibility Settings](https://www.playstation.com/en-us/games/the-last-of-us-part-ii/accessibility/) - An example of extensive accessibility settings in a 3D game.
10. [Human Interface Guidelines: Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) - Apple's accessibility guidance for designing on its platforms, including visionOS.

<br />

## Additional Accessibility Guidelines

1. [Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/) - A reference for inclusive game design, flexible enough to accommodate XR applications.

2. [Meta - Designing Accessible VR](https://developers.meta.com/vr/design/accessibility/) - Meta's accessibility guidelines for VR developers (formerly the Oculus guidelines). Covers inputs and interactions, assistive technology, captions, hearing and mobility controls, color contrast, text sizing, screen readers, focus indicators and testing, with a checklist.

3. [10 Usability Heuristics Applied to Virtual Reality](https://www.nngroup.com/articles/usability-heuristics-virtual-reality/) - Jakob Nielsen's 10 usability heuristics for interface design, as applied to virtual reality.

4. [An IllegallySighted Look at VR Accessibility](https://www.youtube.com/watch?v=mhQs7tsNHRI&ab_channel=IllegallySighted) - A presentation on some of the challenges and possible solutions for low-vision VR circa 2017.

5. [Barriers Browser](https://www.bbc.co.uk/accessibility/forproducts/xr/barriers) - A report from the BBC focused on motor and cognitive barriers to using VR for people with disabilities.

6. [SpoonieVR VR Accessibility Chart](https://web.archive.org/web/20230328173642/https://spoonievr.com/chart/) - A spreadsheet started by individuals with disabilities to track accessibility for various games and applications on the market. *Note: The SpoonieVR site is offline, so the link points to an archived copy from 2023. The [chart's responses](https://docs.google.com/spreadsheets/d/e/2PACX-1vQ21pFBdyJi-MFJNyVrYrEgrInQDxMp_PHjYn1WB5Zn2sRPGmIx5-K3l6dpQZ7X8a9MZ8TFS-AwzR_i/pubhtml?gid=851360186&single=true) are still online. The most recent is from January 2024.*

7. [The Design of Virtual And Augmented Reality - Designing for Accessibility](https://aliheston.gitbook.io/the-design-of-virtual-and-augmented-reality/the-foundations-of-vr-and-ar/designing-for-accessibility) by Alexandria Heston - A great summary of accessible design in XR, as part of Heston's thorough guide on the design of VR and AR.

8. [Accessibility Matrix](https://bit.ly/SGmatrix) - A spreadsheet from Schell Games for developers to make VR games more accessible.

9. [The Value of Inclusively Designed XR Workplace Tools](https://xraccess.org/bcxr-report/) - XR Access' report laying out reasons why organizations adopting XR technologies must think about disability inclusion and accessibility as they pivot to hybrid work and maintain business operations.

10. [The IEEE Global Initiative on Ethics of Extended Reality: Ethics and Diversity, Inclusion, and Accessibility](https://ieeexplore.ieee.org/document/9727122) - A report from the IEEE on ethics-related issues to support the inclusive development, design, and deployment of XR applications.

11. [Understanding Function to Design for Disabilities](https://learn.microsoft.com/en-us/surface/inclusive-tech-lab/understanding-function-to-design-for-disabilities) - A resource from the Microsoft Inclusive Tech Lab outlining the cognitive, mobility, vision, hearing, speech, and sensory demands of the technology we all use daily. It illustrates barriers a person faces when they experience a mismatched interaction between their level of abilities and the design of a product.

<br />

## Research

<a href="https://github.com/MadisonAbilityLab/VRSight"><img src="https://raw.githubusercontent.com/dkillough/vrsight-images/7735b4f249b2a94c79f20903bcbc67b117faead1/comparison-noletters.png" width="240" align="left" alt="VRSight Comparison Image demonstrating object detection, depth estimation, and spatial audio output from the same image of two hands reaching out towards a table with interactive objects."></a>[VRSight: An AI-Driven Scene Description System to Improve Virtual Reality Accessibility for Blind People](https://github.com/MadisonAbilityLab/VRSight)

A research tool that uses AI to describe VR scenes to blind and low vision people through spatial audio, without changes to individual apps. It should work with any headset whose view can be cast to a computer. *Note: Setup takes about an hour and likely requires help from a sighted person who knows the command line.*

<br />

<a href="https://dl.acm.org/doi/10.1145/3544549.3583909"><img src="https://i.ytimg.com/vi/RbbIu2T9DTE/maxresdefault.jpg" width="240" align="left" alt="Scene Weaving"></a>[Scene Weaving: An Interactional Metaphor to Enable Blind Users’ Experience in 3D Virtual Environments](https://dl.acm.org/doi/10.1145/3544549.3583909)

"Dear god, please not another screen reader." -Harsha | This innovative approach to blind access to XR, developed by Microsoft Research, addresses the inadequacy of screen readers in 3D environments by combining a series of top-down and bottom-up mechanisms to enable both local exploration and top-down navigation. Also watch: [Scene Weaving - XR Access](https://www.youtube.com/watch?v=RbbIu2T9DTE)

<br />

<a href="https://dl.acm.org/doi/10.1145/3706370.3732894"><img src="images/lemmings.jpg" width="240" align="left" alt="Various gestures made while playing the ScOTT a gestural music instrument built with Lemmings."></a>[Lemmings: Creating Re-mappable Gestures For More Accessible Immersive Experiences](https://dl.acm.org/doi/10.1145/3706370.3732894)

This paper describes Lemmings, an in-development open source code library created by Justin Berry's team at Yale to enable custom gesture interactions for people with mobility disabilities. Watch the presentation at the 2025 XR Access Symposium here: [Lemmings - Making Immersive Media Accessible | Justin Berry](https://www.youtube.com/watch?v=h2eXGIxhnwo&t=6955s)

<br />

<a href="https://ceal.cs.columbia.edu/surveyor/"><img src="https://ceal.cs.columbia.edu/static/images/surveyor/overview.jpg" width="240" align="left" alt="Interior view of a medium-sized room with several large crates side-by-side. There is an opening between two of the crates, and an open doorway is at the far end of the room. The player is in front of this open doorway. There are red, yellow, and green boxes drawn on the ground, and a purple line extending from the player."></a>[Surveyor](https://ceal.cs.columbia.edu/surveyor/)

A research tool that helps blind and low vision players explore game worlds and find things for themselves, instead of following a set path. Players scan their surroundings by direction while the tool tracks what they've already explored. Watch: [Beyond Access: Meaningful Accessibility in Video Games](https://www.youtube.com/watch?v=h2eXGIxhnwo&t=2265s)

<br />

<a href="https://www.mdpi.com/2813-2084/4/2/25"><img src="https://xraccess.org/wp-content/uploads/2025/10/Did-You-Hear-That-Wink.png" width="240" align="left" alt="Title: Did You Hear That Wink? Subtitle: Non-Visual, Non-Verbal Social Interaction Patterns from the Audio Game Community. Background: A girl plays with a VR headset while students interact in the background."></a>[Creating Non-Visual Non-Verbal Social Interactions in Virtual Reality](https://www.mdpi.com/2813-2084/4/2/25)

Design patterns for social interaction in VR that works without vision, including for people who are totally blind. Five leading audio game developers helped define 29 non-verbal interactions, such as movement and emotes. Also watch: [Did You Hear That Wink? Non-Visual, Non-Verbal Social Interaction Patterns from the Audio Game Community](https://www.youtube.com/watch?v=K8wn67dYS1c)

<br />

<a href="https://dl.acm.org/doi/abs/10.1145/3597638.3608386"><img src="https://xraccess.org/wp-content/uploads/2023/09/Sighted-Guide.png" width="240" align="left" alt="In a virtual reality environment, two avatars stand close together, mimicking each other's stance."></a>[“The Guide Has Your Back”: Exploring How Sighted Guides Can Enhance Accessibility in Social Virtual Reality for Blind and Low Vision People](https://dl.acm.org/doi/abs/10.1145/3597638.3608386)

A framework that lets a blind or low vision person in social VR hold on to a sighted guide, move with them and hear their surroundings described. The authors studied it with 16 blind and low vision participants, whose preferences varied widely. Watch: [The Guide Has Your Back: Exploring How Sighted Guides Can Enhance Accessibility in Social Virtual Reality for Blind and Low Vision People](https://www.youtube.com/watch?v=72t9dlZKeOc)

<br />

<a href="https://arxiv.org/abs/2403.15604"><img src="https://xraccess.org/wp-content/uploads/2024/02/teaser1-800x320.png" width="240" align="left" alt="18 images randomly sampled from the diary study. These examples represent four of the most common goals: The first three images are examples of (A) Getting a scene description, the next six images are examples of (B) identifying features of objects, the next four images are examples of (C) obtaining the identity of a subject in the scene, and the last five are examples of (D) learning about the application."></a>[Investigating Use Cases of AI-Powered Scene Description Applications for Blind and Low Vision People](https://arxiv.org/abs/2403.15604)

A two-week diary study in which 16 blind and low vision people used an app that describes photos with AI. It looks at what they wanted to know, and finds that they rated the descriptions fairly low for satisfaction and trust.

<br />

## W3C Standards

1. [XAUR: XR Accessibility User Requirements](https://www.w3.org/TR/xaur/) - User needs and requirements for virtual, augmented and mixed reality, including magnification, voice commands, captions, spatial audio alternatives and avoiding sickness triggers.

2. [SAUR: Synchronization Accessibility User Requirements](https://www.w3.org/TR/saur/) - How closely captions, sign language interpretation and descriptions need to stay in sync with audio and video, based on a review of research. It also applies to live communication and immersive environments.

3. [NAUR: Natural Language Interface Accessibility User Requirements](https://www.w3.org/TR/naur/) - How chatbots, smart speakers and other natural language interfaces can work for people with disabilities, covering speech recognition, clear language, enough time to respond and recovering from errors.

4. [RAUR: RTC Accessibility User Requirements](https://www.w3.org/TR/raur/) - Accessibility needs in calls and other real-time communication, such as captions, signing, real-time text, relay services and video quality.

5. [Accessibility of Remote Meetings](https://www.w3.org/TR/remote-meetings/) - Guidance on making remote and hybrid meetings accessible, from choosing software and preparing materials to what hosts and participants can do.

6. [CTAUR: Collaboration Tools Accessibility User Requirements](https://www.w3.org/TR/ctaur/) - Looks at accessibility when people work together online, including co-editing, annotations, version control, notifications and access controls.

7. [MAUR: Media Accessibility User Requirements](https://www.w3.org/TR/media-accessibility-reqs/) - Requirements for audio and video on the web, organized by type of disability and by alternatives such as captions, described video, sign translation and transcripts. Includes a checklist.

8. [Core Accessibility API Mappings 1.2](https://www.w3.org/TR/core-aam-1.2/) - A technical specification for browser makers on exposing web content, including ARIA roles, states and properties, to the accessibility APIs that assistive technologies use.

9. [Graphics Accessibility API Mappings](https://www.w3.org/TR/graphics-aam-1.0/) - A technical specification for browser makers on exposing graphics such as SVG to assistive technologies, so that charts and diagrams can carry meaning.

10. [Recommendations for Accessible Captions in 360 Degree Video](https://www.w3.org/community/reports/immersive-captions/CG-FINAL-360-captions-20240412/) - The W3C Immersive Caption Community Group's recommendations on accessible captions for 360 degree video, including speaker identification, caption anchoring, seek by caption, and more.

<br />

## Platform-specific Solutions

| Platform | Supported Devices |
|---|---|
| [Android XR](#android-xr) | Android XR headsets and glasses |
| [ARCore](#arcore) | Android |
| [ARKit](#arkit) | iOS |
| [Meta Quest](#meta-quest) | Meta Quest headsets |
| [Unity](#unity) | Many |
| [Unreal](#unreal-engine) | Many |
| [Vision Pro](#vision-pro) | Apple Vision Pro |
| [WebXR](#webxr) | Web browsers |
| [Windows Mixed Reality](#windows-mixed-reality-toolkit) | Microsoft HoloLens, HoloLens 2 and Windows Mixed Reality headsets (all discontinued, see the note in that section) |

### Android XR

1. [Android XR design considerations](https://developer.android.com/design/ui/xr/guides/considerations) - Google's design advice for Android XR apps. Accessibility comes up throughout rather than in one section: one-handed alternatives to two-handed gestures, remappable controller buttons, and subtitles alongside spatial audio.
2. [Android XR design foundations](https://developer.android.com/design/ui/xr/guides/foundations) - Covers input on Android XR, including letting people customize input methods and offering alternatives to eye tracking.

### ARCore

<img src="images/arcore.png" alt="" width="220" align="right">

1. [ARCore Home](https://developers.google.com/ar) - An overview of ARCore, Google's development toolkit for Android.
2. [Build accessible apps](https://developer.android.com/guide/topics/ui/accessibility) - Android's general accessibility guide for developers. *Note: Not specific to AR.*

<br clear="right" />

### ARKit

<img src="images/arkit.png" alt="" width="220" align="right">

1. [ARKit Home](https://developer.apple.com/augmented-reality/arkit/) - An overview of ARKit, Apple's development toolkit for iOS.
2. [Apple’s ARKit Documentation](https://developer.apple.com/documentation/arkit) - Development details for ARKit.

<br clear="right" />

### Meta Quest

1. [Accessibility features for Meta Quest](https://www.meta.com/help/quest/674999931400954/) - Meta's guide to the headset's built-in vision, hearing and mobility settings, including height adjustment, audio balance, color correction, text to speech and a screen reader.
2. [Meta - Designing Accessible VR](https://developers.meta.com/vr/design/accessibility/) - Meta's accessibility guidelines for VR developers.
3. [Meta Horizon Store Virtual Reality Checks (VRCs)](https://developers.meta.com/horizon/resources/publish-quest-req/) - The checks Meta applies to apps in its store. The accessibility section has nine checks, such as playing without audio, playing with one hand, and turning the view without moving your head. All nine are recommended, not required.

### Unity

<img src="images/unity.png" alt="" width="220" align="right">

1. [Unity Tutorials](https://learn.unity.com/) - Unity's suite of tutorials. Look for the "XR Development" category.

2. [Unity Accessibility Plugin](https://github.com/mikrima/UnityAccessibilityPlugin) - A Unity plugin that brings screen reader functionality to Unity applications. Supports Android, iOS, Windows, Mac, and WebGL up to Unity 2020.1. *Note: may require additional development to work with XR headsets. Last updated in 2023.*

3. [Unity accessibility module](https://docs.unity3d.com/ScriptReference/UnityEngine.AccessibilityModule.html) - Unity's built-in accessibility APIs, including the hierarchy that screen readers use. *Note: The documentation links to guidance for mobile apps and doesn't mention XR.*

4. [Apple Unity Plug-Ins](https://github.com/apple/unityplugins) - Exposes a selection of Apple platform frameworks to Unity developers, including accessibility features like VoiceOver. [See video here.](https://developer.apple.com/videos/play/wwdc2022/10151/) *Note: Unclear how much this interacts with ARKit.*

5. [SeeingVRtoolkit](https://github.com/microsoft/seeingvrtoolkit) - A Unity project featuring a suite of low-vision tools, including magnification, contrast enhancement, remapping, text augmentation, text to speech, and more. *Note: Little development since 2019, apart from a security fix in 2026.*

6. [Unity Documentation - Vision Utility](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityengine/accessibility/visionutility) - A Unity class containing methods to assist with accessibility for users with different vision capabilities. Currently includes one method: Get Color Blind Safe Palette.

7. [Inclusive User Testing in VR](https://devpost.com/software/inclusive-user-testing-in-vr) - The winner of the 2022 MIT Reality Hack, this Unity plugin allows users to directly give feedback in VR and allows user researchers to view this feedback asynchronously using a web-based dashboard.

8. [A11YTK, The Accessibility Toolkit](https://github.com/A11YTK) - An open source Unity package for adding context-aware subtitles in VR, AR, and non-XR environments.

9. [Getting Started With Accessibility: Adding Subtitles](https://developer.vive.com/resources/accessibilty/tutorials/getting-started-with-accessibility-adding-subtitles/) - A guide from Vive Developers on how to add subtitles to XR applications.

10. [GingerVR: An Open Source Repository of Cybersickness Reduction Techniques for Unity](https://ieeexplore.ieee.org/document/9090447) - A paper and plugin package by Samuel Ang and John Quarles including techniques for reducing simulator sickness.

11. [InteractML](https://interactml.com/) - InteractML brings machine learning visual scripting to Unity, empowering game creators to develop novel gameplay mechanics and control schemes without writing code. *Note: Released as an alpha. Its code was last updated in 2024.*

12. [VR Accessibility SDK (Vision)](https://github.com/JustinMorera/VR-Accessibility-SDK) - This toolkit from students at the University of Central Florida features a streamlined set of tools for creating and displaying descriptive text for 3D objects. See also their [design document](https://docs.google.com/document/d/1iIMhPhmA_C5i53ML8hKiUYkyaDVStBKlHXCT8wYiS-E/edit?tab=t.0#heading=h.byux7erzq00h) and [demonstration video](https://www.youtube.com/watch?v=6jOx0Ex7318).

#### Prototype for the People projects

The following solutions were developed as part of XR Access' [Prototype for the People](https://xraccess.org/workstreams/prototype-for-the-people/) program, encouraging open-source development of accessibility code. *Note: Chirp Captions, the Locomotion Accessibility Toolkit and the Vision Accessibility Toolkit were last updated in 2023.*

| Preview | Solution |
|---|---|
| <img src="images/chirp-captions.png" alt="Chirp Caption System for Unity XR"> | [Chirp Captions](https://github.com/XR-Access-Initiative/chirp-captions) <br /><br /> An open-source captions solution for Unity. Offers a means of implementing pre-written captions across multiple speakers, with options for font, etc. Developed by Savio Menifer. |
| <img src="images/locomotion-accessibility-toolkit-still.png" alt="Locomotion Accessibility Toolkit shows a controller legend for snap turning, direct motion and teleportation in a VR scene"> | [Locomotion Accessibility Toolkit](https://github.com/XR-Access-Initiative/Locomotion-Accessibility-Toolkit) <br /><br /> An open-source toolkit featuring multiple modes of locomotion such as teleportation, smooth locomotion, and snap turning. Developed by Shivam Sharma. [Locomotion toolkit animation (GIF)](images/locomotion-accessibility-toolkit.gif) |
| <img src="images/vision-accessibility-toolkit-still.png" alt="Vision Accessibility Toolkit shows a Visual Settings menu with sliders in a VR scene"> | [Vision Accessibility Toolkit](https://github.com/XR-Access-Initiative/Vision-Accessibility-Toolkit) <br /><br /> An open-source toolkit enabling the adjustment of visual settings like brightness, contrast, and hue. Developed by Yuvraj Kadale. [Vision toolkit animation (GIF)](images/vision-accessibility-toolkit.gif) |
| <img src="images/vera-locomotion-toolkit.png" alt="VERA Locomotion Accessibility Toolkit shows a menu allowing user to navigate in VR with switch controls."> | [VERA Locomotion Accessibility Toolkit](https://github.com/CoreyClements1/VERA_SD) <br /><br /> This open source toolkit, developed at UCF in collaboration with the VERA project, enables locomotion and interaction via menus designed for switch inputs. This enables people with severe motor disabilities to interact with VR. See their [VERA Locomotion YouTube Video](https://www.youtube.com/watch?v=ZX9FqlIL7lw&ab_channel=CristianMerino) for details. *Note: This repository is an unsupported archive. Its README says work continues in the [VERA](https://vera.research.ucf.edu/) tools.* |

### Unreal Engine

<img src="images/unreal-engine.png" alt="" width="220" align="right">

1. [Developing for XR Experiences in Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/developing-for-xr-experiences-in-unreal-engine) - Epic's hub for Unreal's XR documentation, including setup, input, UI and performance.

2. [Accessible Design with Unreal Engine](https://dev.epicgames.com/community/learning/courses/7M1/accessible-design-with-unreal-engine) - A free 43-minute course from Epic on subtitles, color vision settings and accessible user interfaces in Unreal. *Note: Made for Unreal Engine 4.26 and last updated in 2022.*

3. [Unreal Engine Accessibility Toolkit](https://www.fab.com/listings/86b3b74f-7d8c-4ce3-9803-5d692ff124a4) - A toolkit designed to empower developers to make their projects accessible to a wider audience. (Not specific to XR.)

<br clear="right" />

### Vision Pro

<img src="images/vision-pro.png" alt="" width="220" align="right">

1. [Vision Pro Accessibility User Guide](https://support.apple.com/guide/apple-vision-pro/get-started-with-accessibility-features-tan426c48bdc/visionos) - An overview of Vision Pro's accessibility settings and how to enable them. You can also reference this [detailed walkthrough by Brian Tong](https://www.youtube.com/watch?v=b-GLz_VMCe4&ab_channel=BrianTong).
2. [Get Started with visionOS](https://developer.apple.com/visionos/get-started/) - Apple's starting point for building Vision Pro apps, including an "Embrace inclusion" section on accessibility labels, navigation and captions.
3. [Create Accessible Spatial Experiences](https://developer.apple.com/videos/play/wwdc2023/10034) - This video, released at WWDC23, covers the basics of how developers can implement Vision Pro's accessibility features in their own applications.
4. [Accessibility for UIKit](https://developer.apple.com/documentation/uikit/accessibility-for-uikit) - visionOS apps can be built with UIKit, so you can use UIKit's accessibility tools to check user preferences and enable or disable features like motion controls.
5. [Human Interface Guidelines: Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) - Apple's design guidance for making apps accessible across its platforms.

<br clear="right" />

### WebXR

<img src="images/webxr.png" alt="" width="220" align="right">

1. [WebXR home](https://immersiveweb.dev/) - An overview of WebXR, an API that enables web browsers access to input and output capabilities of XR devices.

2. [WebXR Device API](https://www.w3.org/TR/webxr/) - The W3C specification describing support for accessing virtual reality (VR) and augmented reality (AR) devices, including sensors and head-mounted displays, on the Web.

3. [Accessibility Considerations for the WebXR Device API](https://github.com/immersive-web/webxr/blob/7e8bd897a961ca703e55144e0c1415d95b12074c/accessibility-considerations-explainer.md) - Accessibility considerations for WebXR, as released by the Immersive Web W3C group.

4. [A-Frame](https://aframe.io/) - A web framework for building XR experiences using HTML.

5. [AccessibleLocomotionWebXR](https://github.com/rdub80/aframe-binary-controls) - An A-Frame component developed by Roland Dubois that enables quadriplegic users to navigate WebVR spaces with binary input (sip-and-puff or other assistive technology) for an augmented locomotion interface.

6. [Interacting with Objects in an Inclusive Virtual Environment](https://equalentry.com/interacting-with-objects-in-an-inclusive-virtual-environment/) - An experiment in creating 3D object text alternatives using WebXR.

<br clear="right" />

### Windows Mixed Reality Toolkit

<img src="images/windows-mixed-reality.png" alt="" width="200" align="right">

*Note: Windows Mixed Reality was [removed from Windows 11 in version 24H2](https://learn.microsoft.com/en-us/windows/whats-new/removed-features), and Microsoft [stopped making HoloLens 2 in 2024](https://roadtovr.com/microsoft-hololens-2-discontinued-support-2027-hololens-3/), with critical security updates through 2027. These resources are kept for reference.*

1. [MRTK home](https://learn.microsoft.com/en-us/windows/mixed-reality/mrtk-unity/mrtk3-overview/) - Overview of the Mixed Reality Toolkit (MRTK), a project started by Microsoft that enables development for mixed reality applications in Unity. It is now maintained by the [Mixed Reality Toolkit Organization](https://github.com/MixedRealityToolkit/MixedRealityToolkit-Unity), whose maintainers come from several companies.
2. [SignAR](https://github.com/eacooper/HoloLensSignARApp) - A HoloLens app for detecting, reading, and displaying text in the environment. See accompanying paper, [An Augmented Reality Sign-reading Assistant for Users with Reduced Vision](https://doi.org/10.1371/journal.pone.0210630). *Note: Uses Unity 5.4.0f3.*

<br clear="right" />

## Developer Communities

1. [Emerging Technology Accessibility](https://tinyurl.com/eta-discord) - The successor to the XR Access Slack, this Discord community founded by former XR Access director Dylan Fox is a space for people to discuss the latest technologies, tools, and policies affecting accessibility, and especially to capture the great but often hidden work that scientists around the world are doing to leverage tech as assistive tools and make it more accessible overall.

2. [A11yVR Meetup](https://www.meetup.com/a11yvr/) - A Meetup for people who want to discuss topics around accessibility in technology for people with disabilities that apply to XR. Organized by Thomas Logan, founder of [Equal Entry](https://equalentry.com).

3. [MIT Reality Hack](https://www.realityhackatmit.com/) - Reality Hack is an annual community-run XR hackathon composed of thought leaders, brand mentors and creators, participants, students, and technology lovers, who come together and attend tech workshops, talks, discussions, fireside chats, collaborations, hacking, and more.

4. [IGDA Game Accessibility Special Interest Group (IGDA-GASIG)](https://igda-gasig.org/) - A group of developers dedicated to gaming accessibility, with frequent forays into XR. Be sure to watch the Game Developers Conference 2021 videos on the [IGDA-GASIG YouTube Channel.](https://www.youtube.com/channel/UCKWG26bBd7TOiaLtc_crqvw)

5. [W3C Immersive Captions Community Group](https://www.w3.org/community/immersive-captions/) - A community group of the W3C devoted to determining best practices for captions in immersive environments. Frequently includes exploration of prototypes.

6. [AudioGames.net](https://audiogames.net/) - A forum focused on audio-only games, full of blind gamers.

<br />

## Resources for Disabled Developers

### Development Tools

1. [WalkinVRDriver](https://www.walkinvrdriver.com/) - Software for SteamVR that offers accessibility features to people with disabilities, such as co-piloting, virtual motion and rotation, and Kinect-based controller replacement.

2. [Quha Zono](https://www.quha.com/products/quha-zono/) - A gyroscopic, head-based mouse designed for people with motor disabilities. Its successor is the Quha Zono 2.

3. [EarSwitch](https://www.earswitch.co.uk/) - A switch operated by tensing a small muscle in the ear, for hands-free control.

<br />

### Organizations and Articles

1. [Accessibility Unlocked](https://www.accessunlocked.games/) - An alliance of disabled, neurodiverse, gender diverse, queer and allies working to change the shape of game development in Australia and New Zealand.

2. [A Hacker's Guide to XR Accessibility](https://medium.com/@dylan.r.fox/a-hackers-guide-to-xr-accessibility-13a5ba0219c8) - An article for hackathon participants working on immersive technologies. Includes guidance on accessibility, open source codebases, and hacking suggestions.

<br />

## User Testing Resources

Some organizations that may be able to support user testing by people with disabilities:

1. [Fable](https://makeitfable.com/) - An online platform to facilitate digital accessibility testing.

2. [AbleGamers Player Panels](https://ablegamers.org/player-panels/) - A community of players with disabilities ready to test games, facilitated by the AbleGamers charity.

3. [Open Inclusion](https://openinclusion.com/) - A UK-based inclusive research and solutions consultancy, specializing in accessible design.

4. [Measuring simulator sickness in VR: a guide for UX researchers](https://uxdesign.cc/measuring-simulator-sickness-in-vr-a-guide-for-ux-researchers-f2d7155aff38) - An article by Melissa Schmitz on how to understand and mitigate the impact of simulator sickness on VR users.

<br />

## Miscellaneous Resources

1. [The Locomotion Vault](https://locomotionvault.github.io/) - A database of all known locomotion methods in virtual reality. Allows sorting by accessibility and many other factors.

2. [Accessible Mixed Reality Project](https://www.microsoft.com/en-us/research/project/accessible-mixed-realityanast/) - A collection of research on how to design mixed reality (including AR and VR) so that they are usable by and useful to people of all abilities.

3. [Wearable Interactions for Users with Motor Impairments](https://drive.google.com/file/d/1Gg7RL25fTNqrLl941SwgyIxe7OHZKaRM/view) - A systematic literature review of wearable interactions. Useful for determining which wearables and motions are accessible for people with motor impairments. Also see [video.](https://www.youtube.com/watch?v=TzhLGH5ilLo&ab_channel=ACMSIGACCESS)

4. [Equal Entry AR/VR/XR Articles](https://equalentry.com/category/ar-vr-xr/) - A collection of articles from Equal Entry about XR accessibility.

5. [The Last of Us Part II Accessibility Settings](https://www.playstation.com/en-us/games/the-last-of-us-part-ii/accessibility/) - A comprehensive set of accessibility features in Naughty Dog's third-person action game, The Last Of Us Part II. Not in XR but highly relevant for navigating in 3D environments.

6. [VR Chat Speech to Text](https://vrcstt.com/specs/) - A speech-to-text program for VR Chat and other programs that allows you to caption your speech by giving your avatar a speech bubble.

7. [SubLynk](https://devpost.com/software/sublynk) - Developed at MIT Reality Hack 2024, Sublynk is an AR Quest3 App that displays subtitles (English & Signed Exact English) over the head of a speaker in real time.

8. [Sign Language Mocap Archive](https://github.com/StudioGalt/Sign-Language-Mocap-Archive) - An open source archive of motion-captured recordings of American Sign Language compiled by Studio Galt, including avatar-based playback.

9. [USD Accessibility Schema (Prototype)](https://github.com/dgovil/USD-proposals/blob/accessibility/proposals/accessibility/README.md) - Proposed accessibility schema for the USD format for large 3D content.

10. [Dagstuhl 2024 Zotero](https://www.zotero.org/groups/5654291/accessiblexr-dagstuhl2024) - A collection of XR accessibility research curated at the 2024 Dagstuhl Schloss seminar on XR Accessibility.

<br />

---

*Last reviewed: December 2026. Links are checked automatically every month. Spot something out of date? [Let us know](https://github.com/XRAccessibility/xraccessibility.github.io/issues/new/choose).*

The organizers would like to thank [Allison Cassels](https://allisoncassels.com/) for her support in improving the design of this page.

## License

<a rel="license" href="https://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" align="right" /></a>
Except where noted below, the text of this page is licensed under a <a rel="license" href="https://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a> ([full text](https://github.com/XRAccessibility/xraccessibility.github.io/blob/main/LICENSE)). Code in this repository's `.github` folder is available under the [MIT License](https://github.com/XRAccessibility/xraccessibility.github.io/blob/main/.github/LICENSE).

These licenses don't cover third-party material, including images, logos, trademarks, text quoted or excerpted from other sources, and the linked resources themselves. Those belong to their owners.
