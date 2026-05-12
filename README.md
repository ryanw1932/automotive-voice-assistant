## automotive-voice-assistant
Intent classification system for vehicle cockpit commands using Google Vertex AI. I had gripes with the current system in my car so I thought I would try to outdo it. Don't think I did.

This project implements a full production-grade ML inference pipeline:
## Pipeline
- **Data Engineering:** Processes custom automotive utterance datasets (CSV) for training.
- **Cloud Deployment:** Hosts a tabular classification model on Vertex AI for low-latency predictions.
- **Secure Inference:** Utilizes gRPC and Python SDKs to send voice data to remote endpoints.
- **Enterprise Security:** Implements Application Default Credentials (ADC) for secure, keyless authentication.

Designed to simulate real-world cockpit software systems used in modern vehicles, where local hardware offloads complex natural language processing to cloud-native endpoints.

Note: Update the project, location, and endpoint IDs in `car.py` to match your own Google Cloud resources.

## How to Run
1. Install dependencies:
pip install google-cloud-aiplatform

2. Authenticate with Google Cloud:
- Install the Google Cloud CLI
- Run: `gcloud auth application-default login`

3. Configure your script:
- Open `car.py`
- Update `project`, `location`, and `endpoint_id` with your details from the Cloud Console.

4. Run the app:
python car.py
