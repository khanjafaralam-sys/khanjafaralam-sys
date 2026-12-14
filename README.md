<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Jafar Alam Khan. Robots that listen. Trading ideas put to the test." src="assets/banner-light.svg" width="100%">
</picture>

## Hi, I'm Jafar

I'm a B.Tech Robotics and Automation student at Symbiosis Institute of Technology. I work where code meets something real: a robot arm that follows plain English, or a trading idea that has to survive its own costs.

**What I bring:** quantitative research in Python, AI applications built on language models, and robotics from camera to gripper.

## Start here: [Futures Curve Engine](https://github.com/khanjafaralam-sys/futures-curve-engine)

**Do US Treasury butterfly trades still make money after costs?** I fixed the rules first, then tested them on 2012 to 2026. The small profit before costs became a loss after them, and the project shows exactly where the money went.

<a href="https://github.com/khanjafaralam-sys/futures-curve-engine"><img src="https://raw.githubusercontent.com/khanjafaralam-sys/futures-curve-engine/main/docs/linkedin.png" width="520" alt="Cumulative strategy profit, 2012 to 2026: up $0.49m before costs, down $0.70m after costs"></a>

- Live SOFR futures curve with the implied Fed path
- PCA and Kalman hedging, walk-forward testing and checks for overfitting
- C++ order book simulator that compares three ways to execute the trade

`Python` `C++` `NumPy` `pandas`

Built with Claude Code as a coding partner.

## More projects, strongest first

| | Project | What it does | Built with |
|---|---|---|---|
| 2 | 📉 **[BTC Market Maker](https://github.com/khanjafaralam-sys/hft-market-maker)** | My first version showed a $9,664 profit. I found the timing bug behind it, rebuilt the test on 90 million trades, and published the real answer: a loss | Python, Polars, scikit-learn |
| 3 | 🦾 **[ArmPi Gemini Commander](https://github.com/khanjafaralam-sys/xarm_gemini)** | Type "move the red block to the left bin" and the code finds the block by camera, works out the arm movement, and picks and places it | Python, Gemini, computer vision, inverse kinematics |
| 4 | 🧠 **[xArm Task Planner](https://github.com/khanjafaralam-sys/xarm-task-planner)** | Turns instructions into robot plans, rehearses each one, and checks the reach in a physics simulator before anything moves | Python, MuJoCo, OpenCV, Pydantic |
| 5 | 🎬 **[Promo Finder](https://github.com/khanjafaralam-sys/kuku-promo-finder)** | Reads a drama screenplay and ranks the best 20 to 60 second clips to promote it | Python, Streamlit, optional LLM judge |
| 6 | 🤝 **[Autonomous VC Firm](https://github.com/khanjafaralam-sys/autonomous-vc-firm)** | Seven AI agents research a startup pitch and give a yes or no. Plain code then flags any number they invented | CrewAI, Ollama, Streamlit |
| 7 | 💼 **[AI Interview Simulator](https://github.com/khanjafaralam-sys/ai-interview-simulator)** | Reads a web page about a company, then interviews you in the style of its hiring manager | FastAPI, LangChain, Groq |
| 8 | ⚽ **[World Cup Predictor](https://github.com/khanjafaralam-sys/world-cup-predictor)** | Estimates win chances and likely scores from team ratings | pandas, Elo, Poisson model |

Projects 2, 4 and 6 were rebuilt with Claude Code as a coding partner. Each README says what was wrong before.

## Skills

| Area | What I've used in these projects |
|---|---|
| **Quant research** | Backtesting, lookahead checks, yield curves, order flow, PCA, Kalman filters, transaction costs |
| **AI applications** | LLM agents, structured outputs, evaluations, checks for invented facts, FastAPI, Streamlit |
| **Robotics** | Camera calibration, marker and colour detection, inverse kinematics, MuJoCo, Raspberry Pi |
| **Languages and data** | Python, C++, SQL, pandas, Polars, NumPy, Tableau |

## How I work

1. **Decide the test before seeing the answer.** It's the only way to trust the answer.
2. **Publish what didn't work.** A clear "no" saves more money than a lucky "yes".
3. **Finish with something people can run.**

## Let's talk

I'm always happy to talk about markets, robots or AI. The easiest way to reach me is to [open an issue here](https://github.com/khanjafaralam-sys/khanjafaralam-sys/issues/new), or see my [Tableau work](https://public.tableau.com/app/profile/jafar.khan2989).
