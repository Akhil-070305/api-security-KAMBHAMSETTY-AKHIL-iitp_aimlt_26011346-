# API Security Assignment

## Overview
This project demonstrates secure handling of API keys, proper error handling, and user privacy protection using the OpenWeatherMap API.

## Security Improvements
- Removed hardcoded API key and stored it in a `.env` file
- Added rate limit handling (429 error)
- Prevented logging of user location data

## Answers

### 1. Real-world consequences of exposing an API key
Exposing an API key can lead to unauthorized usage, financial loss, and service abuse. Attackers may consume API limits or access sensitive data, potentially causing downtime or legal issues.

### 2. Why logging city names is prohibited
City names can be considered personal data when linked to users. Logging such data violates privacy principles like data minimization under GDPR, which requires collecting only necessary data.
