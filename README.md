# Serverless Fitness Logger

Track workouts, view history, and see progress charts. Built with a serverless AWS stack.

## Features
- Log workouts with sets, reps, and weight
- Workout history and progress pages
- Responsive UI
- Serverless backend on AWS

## Tech
- Frontend: HTML, CSS, JavaScript
- Backend: AWS Lambda (Python)
- Database: DynamoDB
- API: API Gateway
- Hosting: S3
- Infrastructure: CloudFormation

## Project structure
- `frontend/` static site
- `backend/` Lambda functions
- `infrastructure/` CloudFormation template
- `docs/` setup and deployment guides
- `screenshots/` UI and AWS console images

## Quick start (local)
1. Set your API endpoint in `frontend/aws-config.js`.
2. Open `frontend/index.html` in a browser.

Optional: serve locally
- `python -m http.server` inside `frontend/`

## Deployment (AWS)
1. Use `infrastructure/cloudformation-template.yaml` to create AWS resources.
2. Follow `docs/deployment-guide.md`.
3. Update `frontend/aws-config.js` with your API Gateway URL and region.
4. Upload the `frontend/` folder to S3 static hosting.

## Notes
- Keep `.env` and AWS credentials out of git.

## Author
Om Srivastava
# fitness_logger
# fitness_logger
