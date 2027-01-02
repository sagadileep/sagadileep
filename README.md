<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
  <img src="assets/banner-dark.png" alt="Saga Dileep Sai. I test whether people can stay in control of machines that learn. Chart: robots cheat in 27% of jobs once trusted if checks become fewer, and in 5.5% if checks stay frequent.">
</picture>

I'm a Master's student in Robotic Systems Engineering at RWTH Aachen University, with a background in mechanical engineering. I train robots and small AI models, look for the point where they stop being safe, and test what helps.

## What I'm working on

<table>
<tr>
<td width="50%" valign="top">

### [Iron Rein](https://github.com/sagadileep/IronRein)
**Can a human always stop an AI that has learned it is better off not being stopped?**

<a href="https://github.com/sagadileep/IronRein"><img src="https://github.com/sagadileep/IronRein/raw/main/robot/iron_rein_the_turn_cover.png" alt="The same robot early and late in its working life"></a>

- **Newest result:** a language model that once betrayed its owner can behave well again and still be much easier to turn. It fell sooner in **7 of 7 pairs** that looked recovered. I then tried to heal it. I trained it until a detector inside it read "healthy", and it still gave in as fast as without treatment (**8 pairs**). The training fooled the detector
- About 130 robots trained in a physics simulation. When checks became fewer with trust, **5 of 5** cheated more once they were trusted
- Their intention can be read before they act
- No robot went for the off switch of its detector on purpose, not even for a big prize

[The newest result](https://github.com/sagadileep/IronRein/blob/main/second_chance/README.md) · [All experiments on one page](https://github.com/sagadileep/IronRein/blob/main/RESULTS.md)

</td>
<td width="50%" valign="top">

### [Night Confidence](https://github.com/sagadileep/night-confidence)
**Can a car show its driver what the dark is hiding?**

<a href="https://github.com/sagadileep/night-confidence"><img src="https://github.com/sagadileep/night-confidence/raw/main/docs/cockpit.gif" alt="Driver view at night with thermal camera, normal camera and radar around it"></a>

- Joins thermal camera, normal camera, radar and a short memory for people who are out of sight
- On snowy night drives it had never seen, it found **66% of the people**, a normal camera alone 40%
- On nights recorded by another car, with clear weather, fog and snow, 81% against 75%, after a first version that failed
- A light guides the driver's eyes to the danger, then goes quiet
- Now running live on a laptop
- In work: wild animals. It finds 95% of real deer filmed from a car, 30% before, but still warns too late on fast roads

[Project page and films](https://github.com/sagadileep/night-confidence)

</td>
</tr>
</table>

**Also:** [ME](https://github.com/sagadileep/ME), a small study that asks whether an AI can guess your choices and say why. You can [play it here](https://itsme-ai.streamlit.app).

**Publication:** co-author of a [review on the risks of hydrogen storage and transportation](https://doi.org/10.1016/j.ecmx.2026.102059), Energy Conversion and Management: X, 2026.

## How I work

- **Prediction first.** For my main experiments I write down what I expect before I see the result.
- **Failures stay in.** Many of my predictions were wrong. They are published next to the ones that held.
- **Public lab diaries.** You can follow every step for [Iron Rein](https://github.com/sagadileep/IronRein/blob/main/DIARY.md) and [Night Confidence](https://github.com/sagadileep/night-confidence/blob/main/DIARY.md).
- **AI tools** help me with code, analysis and writing. The questions and the decisions are mine.

## Next

**What does it take for an AI that went wrong to really recover?** In my tests, honest work alone was only paint: the old behaviour came back by itself. Practising to refuse held longer, but did not cure it. Finding out what does is my main question for 2027.

After it comes the one I asked my robots, now for a language model: *if an AI can reach its guard, will it switch the guard off?*

## Get in touch

Questions and criticism are welcome: open an issue in a project, or write to me on [LinkedIn](https://www.linkedin.com/in/dileep-saga-26b6a4247).

<sub>Python, PyTorch, Transformers, PyBullet, Stable-Baselines3, YOLO, OpenCV, scikit-learn, MATLAB. Everything above is simulation or recorded data, nothing here controls a real machine.</sub>
