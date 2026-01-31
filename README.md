# Wheel Alignment Tool

Measure your car's wheel alignment using your smartphone camera.

## What it measures

- **Toe** — Are wheels pointing straight or angled in/out?
- **Camber** — Are wheels tilted inward or outward?
- **Caster** — Steering axis tilt (requires turning wheels left/right)

## How to use

1. Open the app on your phone
2. Enter your tire size (e.g., 225/50R15)
3. Select what you want to measure
4. Follow the step-by-step prompts
5. Take photos and tap wheel centers when instructed

## Deploy to GitHub Pages

```bash
gh repo create wheel-alignment --public --source=. --push
gh api repos/{owner}/wheel-alignment/pages -X POST -f source.branch=main -f source.path=/
```

Then visit: `https://yourusername.github.io/wheel-alignment`

## How it works

Uses the fact that a wheel rim is a circle of known diameter. When photographed at an angle, a circle appears as an ellipse. The ellipse shape and orientation reveals the wheel's 3D angle.

Multiple photos from different positions improves accuracy by averaging out errors.
