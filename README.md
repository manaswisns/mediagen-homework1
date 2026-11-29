# Module 1 Homework: GPU Media Worker
Production AI Agents for Generative Media (DataTalks.Club x Nebius), Module 1.
## Idea
Picture flashcards for teaching singular and plural nouns (one apple / three apples), a first step toward turning English grammar worksheets into video lessons.
## Setup
- Model: `Efficient-Large-Model/Sana_1600M_1024px_diffusers` (text-to-image)
- Run mode: Nebius Serverless AI Endpoint, preemptible L40S (`gpu-l40s-a`, eu-north1)
- 10 images (5 singular/plural pairs) in one run, 512x512, 20 steps, seeds 100-109
## Results
- Startup (Create to container start): ~124 s
- Model ready (container start to ready): ~56 s
- Median generation time: 2.58 s per image
- Projected cost per image at N = 1000: $<your Q7 value> (at $0.81/h, includes disk)
- API comparison: fal Sana at $0.0001 per megapixel, about $0.000026 per 512x512 image. The API is cheaper than self-hosting for this model, so there is no breakeven (0). 
## Notes
- Counts matched the prompts in <your count> of 10 images; singular and plural images do not match each other exactly, because each is a separate generation.
- `homework1.ipynb` uses helper code from the course repository (`code/common.py`, `code/image.py`) and needs a running Sana Endpoint to execute.
- The Endpoint was stopped after the run.
