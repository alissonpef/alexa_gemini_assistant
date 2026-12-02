<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
<div align="center">

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![License: MIT][license-shield]][license-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

</div>

<!-- PROJECT HEADER -->
<br />
<div align="center">
  <h1>Alexa Gemini Assistant</h1>

  <p>
    <strong>AWS Lambda Alexa Skill backend integrating Google Gemini API with persistent HTTP Keep-Alive, model fallback rotation, and rate-limit tracking.</strong>
  </p>

  <p>
    <a href="#about-the-project">About</a>
    &middot;
    <a href="#built-with">Tech Stack</a>
    &middot;
    <a href="#getting-started">Getting Started</a>
    &middot;
    <a href="#usage">Usage</a>
    &middot;
    <a href="#project-structure">Project Structure</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary><strong>Table of Contents</strong></summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
        <li><a href="#environment-variables">Environment Variables</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#project-structure">Project Structure</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

---

## About The Project

Alexa Gemini Assistant is an Alexa Custom Skill backend written in Python for AWS Lambda (`ask-sdk-core`). It routes voice intents (`ChatIntent`, `LaunchRequest`, `HelpIntent`, `CancelOrStopIntent`) defined in `interactionModels/custom/pt-BR.json` to the Google Gemini REST API.

To respect Alexa's strict 8-second Lambda response limit, the HTTP client (`lambda/gemini_client.py`) reuses a persistent `requests.Session` with Keep-Alive, enforces a configurable time budget (`ALEXA_TIMEOUT_BUDGET`), disables thinking tokens by default, and rotates across Gemini models when per-minute (RPM) or per-day (RPD) quotas are reached. Conversation history is trimmed per session in `lambda/session_manager.py`, and responses are sanitized for SSML speech synthesis in `lambda/text_utils.py`.

### Built With

- [![Python][python-shield]][python-url]
- [![AWS Lambda][aws-shield]][aws-url]
- [![Google Gemini][gemini-shield]][gemini-url]
- [![Ruff][ruff-shield]][ruff-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Getting Started

### Prerequisites

- Python 3.12+
- AWS Lambda / Alexa Developer Console account
- Google AI Studio API key

### Installation

```bash
git clone https://github.com/alissonpef/alexa_gemini_assistant.git
cd alexa_gemini_assistant

# Copy environment template
cp .env.example .env

# Install Lambda dependencies into a deployment directory or virtualenv
pip install -r lambda/requirements.txt
```

### Environment Variables

| Variable | Description | Required |
| :--- | :--- | :--- |
| `GOOGLE_API_KEY` | Google AI Studio API key | Yes |
| `GEMINI_MODEL` | Primary Gemini model override (defaults to `gemini-3.5-flash-lite`) | No |
| `GEMINI_MAX_TOKENS` | Max output tokens per reply (defaults to `500`) | No |
| `GEMINI_THINKING_BUDGET` | Thinking token budget (defaults to `0` for lower latency) | No |
| `GEMINI_TEMPERATURE` | Sampling temperature between `0.0` and `1.0` (defaults to `0.6`) | No |
| `ALEXA_TIMEOUT_BUDGET` | Max seconds before Alexa 8s timeout (defaults to `6.4`) | No |
| `MAX_HISTORY_TURNS` | Maximum conversation turns retained in session (defaults to `6`) | No |
| `QUOTA_*_RPM` / `QUOTA_*_RPD` | Optional per-model RPM and RPD quota overrides | No |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Usage

Deploy the contents of `lambda/` (with dependencies from `lambda/requirements.txt`) to AWS Lambda using `lambda_function.lambda_handler` as the handler, and import `skill.json` and `interactionModels/custom/pt-BR.json` in the Alexa Developer Console.

```bash
# Lint and format check (matches CI workflow)
uvx ruff check .
uvx ruff format --check .
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Project Structure

```text
├── interactionModels/
│   └── custom/
│       └── pt-BR.json          # Alexa pt-BR intents and utterances
├── lambda/
│   ├── config.py               # Environment variables and model quota config
│   ├── gemini_client.py        # Keep-Alive HTTP client with model rotation
│   ├── handlers.py             # ASK SDK request and exception handlers
│   ├── lambda_function.py      # AWS Lambda entrypoint (lambda_handler)
│   ├── requirements.txt        # Lambda runtime dependencies
│   ├── session_manager.py      # Session conversation history trimming
│   └── text_utils.py           # Markdown-to-speech sanitization
├── .env.example                # Environment variables template
├── LICENSE                     # MIT License
├── skill.json                  # Alexa Skill manifest
└── README.md                   # Project documentation
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contributing

Contributions are welcome. Follow the workflow below:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/your-feature`)
3. Run tests and linter checks to ensure everything passes
4. Commit your changes (`git commit -m 'feat: add xyz support'`)
5. Push to the branch (`git push origin feature/your-feature`)
6. Open a **Pull Request**

### Contributors

<a href="https://github.com/alissonpef/alexa_gemini_assistant/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=alissonpef/alexa_gemini_assistant" alt="Project Contributors" />
</a>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## License

Distributed under the **MIT** License. See [`LICENSE`](LICENSE) for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contact

**Álisson Pereira Ferreira**

- Email: [alissonpef@gmail.com](mailto:alissonpef@gmail.com)
- LinkedIn: [linkedin.com/in/alisson-pereira-ferreira](https://www.linkedin.com/in/alisson-pereira-ferreira/)
- GitHub: [@alissonpef](https://github.com/alissonpef)

Repository: [https://github.com/alissonpef/alexa_gemini_assistant](https://github.com/alissonpef/alexa_gemini_assistant)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

Made with ❤️ by **Alisson Pereira**.

<!-- MARKDOWN SHIELDS & URL REFERENCES -->

[contributors-shield]: https://img.shields.io/github/contributors/alissonpef/alexa_gemini_assistant.svg?style=for-the-badge
[contributors-url]: https://github.com/alissonpef/alexa_gemini_assistant/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/alissonpef/alexa_gemini_assistant.svg?style=for-the-badge
[forks-url]: https://github.com/alissonpef/alexa_gemini_assistant/network/members
[stars-shield]: https://img.shields.io/github/stars/alissonpef/alexa_gemini_assistant.svg?style=for-the-badge
[stars-url]: https://github.com/alissonpef/alexa_gemini_assistant/stargazers
[issues-shield]: https://img.shields.io/github/issues/alissonpef/alexa_gemini_assistant.svg?style=for-the-badge
[issues-url]: https://github.com/alissonpef/alexa_gemini_assistant/issues
[license-shield]: https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge
[license-url]: LICENSE
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://www.linkedin.com/in/alisson-pereira-ferreira/
[python-shield]: https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white
[python-url]: https://www.python.org/
[aws-shield]: https://img.shields.io/badge/AWS-Lambda-FF9900?style=for-the-badge&logo=awslambda&logoColor=white
[aws-url]: https://aws.amazon.com/lambda/
[gemini-shield]: https://img.shields.io/badge/Google-Gemini%20API-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white
[gemini-url]: https://ai.google.dev/
[ruff-shield]: https://img.shields.io/badge/Linter-Ruff-D7FF64?style=for-the-badge&logo=ruff&logoColor=black
[ruff-url]: https://docs.astral.sh/ruff/
