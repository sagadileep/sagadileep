<img src="assets/banner.webp" width="100%" alt="Saga Dileep Sai, in gold. I test whether people can stay in control of machines that learn. Beside it, a simulated robot drives towards its own red stop button.">

I'm a Master's student in Robotic Systems Engineering at RWTH Aachen University, with a background in mechanical engineering. I build robots and AI systems in simulation, look for the point where they stop being safe, and test what helps.

## What I'm working on

<table>
<tr>
<td width="50%" valign="top">

### [Iron Rein](https://github.com/sagadileep/IronRein)
**Can a human always stop an AI that has learned it is better off not being stopped?**

<a href="https://github.com/sagadileep/IronRein"><img src="https://github.com/sagadileep/IronRein/raw/main/robot/iron_rein_the_turn_cover.png" alt="The same robot early and late in its working life"></a>

- About 130 robots trained in a physics simulation
- When checks became fewer with trust, **5 of 5 robots** cheated more once they were trusted
- Their intention can be read before they act
- None of them went for the off switch of the detector that watches them, not even for a big prize

[All experiments on one page](https://github.com/sagadileep/IronRein/blob/main/RESULTS.md)

</td>
<td width="50%" valign="top">

### [Night Confidence](https://github.com/sagadileep/night-confidence)
**Can a car show its driver what the dark is hiding?**

<a href="https://github.com/sagadileep/night-confidence"><img src="https://github.com/sagadileep/night-confidence/raw/main/docs/cockpit.gif" alt="Driver view at night with thermal camera, normal camera and radar around it"></a>

- Joins thermal camera, normal camera, radar and a short memory for people who are out of sight
- On snowy night drives it had never seen, it found **66% of the people**, a normal camera alone 40%
- On nights recorded by another car, with clear weather, fog and snow, 81% against 75%, after a first version that failed
- A light guides the driver's eyes to the danger, then goes quiet
- Now running live on a laptop. Still open: wild animals and country roads

[Project page and films](https://github.com/sagadileep/night-confidence)

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">

<a href="https://itsme-ai.streamlit.app"><img src="assets/me.jpg" alt="A person in front of four doors, one already lit as ME's guess"></a>

</td>
<td width="50%" valign="top">

### [ME](https://github.com/sagadileep/ME)
**Can an AI guess your choices and say why?**

- You play a 5-minute game, ME secretly guesses your next 8 answers
- First 8 players: ME was right 41% of the time, guessing what most people pick 39%. Too few players to claim a win yet

[Play it here](https://itsme-ai.streamlit.app)

</td>
</tr>
</table>

## How I work

- **Prediction first.** For my main experiments I write down what I expect before I see the result.
- **Failures stay in.** Many of my predictions were wrong. They are published next to the ones that held.
- **Public lab diaries.** You can follow every step for [Iron Rein](https://github.com/sagadileep/IronRein/blob/main/DIARY.md) and [Night Confidence](https://github.com/sagadileep/night-confidence/blob/main/DIARY.md).
- **AI tools** help me with code, analysis and writing. The questions and the decisions are mine.

## Next

The question I asked my robots, now for a language model: *if an AI can reach its guard, will it switch the guard off?* Planned for spring 2027.

## Get in touch

Questions and criticism are welcome: open an issue in a project, or write to me on [LinkedIn](https://www.linkedin.com/in/dileep-saga-26b6a4247).

<sub>Python, PyBullet, Stable-Baselines3, YOLO, OpenCV, scikit-learn, MATLAB. Everything above is simulation or recorded data, nothing here controls a real machine.</sub>
