# MAU (Mental Assistance Unit)

AI-powered multilingual mental health first-response system for India, providing 24/7 emotional support in 22 languages.

## Features

- **Multilingual**: Automatic detection and support for all 22 official Indian languages
- **Crisis Detection**: Real-time identification with immediate intervention protocols
- **Privacy-First**: AES-256 encryption, anonymous access, no registration required
- **Cultural Sensitivity**: Responses adapted to regional customs and contexts
- **24/7 Available**: Web, mobile, SMS, and voice access

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt
npm install

# Configure environment
cp .env.example .env

# Start services
docker-compose up -d
```

Access at `http://localhost:3000`

## Architecture

Microservices-based system with:
- Conversation Engine (orchestration)
- Language Processor (22 languages)
- Sentiment Analyzer (real-time)
- Crisis Detector (sub-second)
- Response Generator (culturally adapted)
- Privacy Manager (encryption/anonymization)

## Testing

```bash
pytest tests/                    # All tests
pytest tests/unit/              # Unit tests
pytest tests/properties/        # Property-based tests
```

## Documentation

- [Requirements](.kiro/specs/mau-mental-health-system/requirements.md)
- [Design](.kiro/specs/mau-mental-health-system/design.md)

## Performance

- Response time: <3s (95%)
- Crisis detection: <1s
- Uptime: 99.9%
- Concurrent users: 10,000+

---

**Disclaimer**: MAU provides emotional support, not medical care. For emergencies, contact emergency services.
