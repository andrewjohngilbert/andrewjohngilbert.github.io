---
title: Research in Video Understanding and Generative AI
description: "Dr Andrew Gilbert's research at the University of Surrey: video understanding, action recognition, audio description, controllable image generation and content provenance."
image: /assets/images/andrew-gilbert-portrait.jpg
top_bar: true
---

# Research in video understanding and generative AI

My research is in machine learning and computer vision, with a focus on AI that understands video and that people can interpret. It covers action recognition, multimodal learning and generative models. Film, television and games often provide the data and test cases, through partnerships at the [Centre for Creative Arts and Technologies (C-CATS)](https://c-cats.ac/).

The projects below are a selection, grouped by topic. The [publications page](/publications/) has the full list.

## Video understanding and action recognition

How can a model learn what is happening in a video, and when, without needing huge amounts of labelled data?

- **[MOFO](https://andrewjohngilbert.github.io/mofo/):** self-supervised learning that focuses on the parts of a video where there is motion.
- **[FILS](https://andrewjohngilbert.github.io/FILS/):** learns video representations by predicting masked features in a language space.
- **[DEL](https://andrewjohngilbert.github.io/DEL_ICCV/):** combines audio and vision to find and classify overlapping actions in long, untrimmed videos.
- **[PLOT-TAL](https://andrewjohngilbert.github.io/PLOT-TAL/):** locates actions in time from only a few training examples.
- **[BiScopeNet](https://andrewjohngilbert.github.io/BiScopeNet/):** recognises what each hand is doing, and with which object, in first-person video.
- **[Generative data augmentation for skeleton action recognition](https://andrewjohngilbert.github.io/SkelActRec/):** synthesises labelled skeleton sequences to improve recognition when data is scarce.

## Human and machine perception

People still recognise actions more reliably than AI models in difficult, real-world video. This work asks why.

- **[Human–AI Divergence](https://andrewjohngilbert.github.io/Human-AI-Divergence/):** compares how people and AI cope when first-person video is cropped or its frames are scrambled.
- **[Human vs. Machine Minds](https://andrewjohngilbert.github.io/HumanvsMachineMinds/):** introduces the Epic ReduAct dataset for comparing human and model recognition.
- **[Seeing Just Enough](https://andrewjohngilbert.github.io/VisualFeats/):** identifies how hands, objects and other visual features contribute to recognising an action.
- **[DEAR](https://andrewjohngilbert.github.io/dear/):** adds estimated depth to improve action recognition in cluttered scenes.

## Action quality and skill assessment

Scoring how well an action is performed is harder than naming it, and a single score says little about why.

- **[UIL-AQA](https://andrewjohngilbert.github.io/UILAQA/):** scores long videos clip by clip and accounts for uncertainty in human judging.
- **[Interpretable long-term action quality assessment](https://andrewjohngilbert.github.io/InterpretAQA/):** makes the contribution of each clip to the final score easier to interpret.
- **[Redundancy-aware ego–exo fusion](https://andrewjohngilbert.github.io/RedundEgoExo/):** estimates proficiency by choosing the most informative camera views instead of using them all.
- **[BoT-Feedback](/papers/bot-feedback/):** uses measurements of body movement to give specific, explainable coaching feedback.

## Audio description, accessibility and storytelling

Following a film or programme means understanding scenes and story as well as individual frames.

- **[DANTE-AD](https://andrewjohngilbert.github.io/DANTE-AD/):** generates audio description for long videos, to support vision-impaired audiences.
- **[Rethinking genre classification](https://andrewjohngilbert.github.io/Rethinking_genre/):** finds fine-grained groupings within broad movie genres.

Current PhD projects extend this to [adaptive audio description, accessible computer games and inclusive board gaming](/phd/#current-phd-students).

## Controllable image and video generation

Generative models are most useful to creative professionals when they can be directed precisely.

- **[Multitwine](https://andrewjohngilbert.github.io/multitwine/):** places several interacting objects into a scene, guided by text and layout.
- **[Thinking Outside the BBox](https://andrewjohngilbert.github.io/BBox/):** adds an object to an image without restricting the result to a drawn mask.
- **[Camera motion control for video diffusion transformers](https://soon-yau.github.io/CameraMotionGuidance/):** improves how accurately generated video follows a requested camera path.
- **[ViscoNet](https://soon-yau.github.io/visconet/):** controls the appearance of generated people using a reference image.
- **[GDB-Reward](/papers/gdb-reward/):** uses design metrics to train better prompts for graphic design.
- **[NeAT](https://andrewjohngilbert.github.io/neat/)** and **[DIFF-NST](https://andrewjohngilbert.github.io/diffnst/):** transfer artistic style between images, with DIFF-NST also adapting the shape of the content.

## Content provenance and creator rights

As generative AI learns from creative work, creators need ways to be credited, to consent and to be paid.

- **[DECORAIT](https://andrewjohngilbert.github.io/Decorait/):** a decentralised registry for opting in or out of AI training. Best Paper at CVMP 2023.
- **[EKILA](https://andrewjohngilbert.github.io/ekila/):** traces and credits the training data behind an AI-generated image.
- **[Content ARCs](https://andrewjohngilbert.github.io/ContentARCs/):** a framework for authenticity, rights and compensation in generative AI.
- **[PDFed](https://andrewjohngilbert.github.io/PDFed/):** decentralised, privacy-aware training for image diffusion models.
- **[PRISM](/papers/prism-semantic-discovery/):** searches separate image archives without revealing the query or the collections.
- **[MultiNeRF](https://andrewjohngilbert.github.io/multinerf-iccv/)** and **[FiLM-CAM](https://yash-research.github.io/filmcam/):** watermarking for 3D scenes and for images.

## Performance capture and production

- **[Total Capture](https://cvssp.org/projects/totalcapture/TotalCapture/):** estimates 3D human pose by combining video with inertial sensors.
- **[Camera tracking systems and their democratisation](https://andrewjohngilbert.github.io/CameraTrackingDemocratization/):** evaluates how accessible camera tracking technology has become beyond specialist studios.

## Work with me

If you'd like to collaborate, [email me](mailto:a.gilbert@surrey.ac.uk). If you're considering a PhD, see [PhD opportunities](/phd/).
