conda create -n motionagent python=3.10
conda activate motionagent
git clone [github.com](https://github.com/szqwu/Motion-Agent.git)
cd Motion-Agent
git clone [github.com](https://github.com/szqwu/Motion-Agent.git)
cd Motion-Agent
python demo.py
Generate a motion of a person walking forward and waving hand.
from motionagent import MotionAgent

agent = MotionAgent(model="Gemma2-2B")

while True:
    command = agent.listen_for_prompt()   # sensor ya microphone input
    motion = agent.generate_motion(command)
    agent.save_motion(motion)
