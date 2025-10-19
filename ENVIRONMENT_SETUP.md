# 🌍 Environment Variables Setup Guide

## Quick Start

### For Local Development
```bash
# Use the main .env file (already configured)
cp .env .env.local  # Optional: create local overrides
```

### For Docker
```bash
# Use Docker-specific environment
cp .env.docker .env
```

### For Production
```bash
# Copy production template and update values
cp .env.production .env
# Edit .env with your production values
```

## 📋 Environment Files Overview

| File | Purpose | When to Use |
|------|---------|-------------|
| `.env` | **Main development environment** | Local development, testing |
| `.env.docker` | **Docker container environment** | Running with Docker/Docker Compose |
| `.env.production` | **Production template** | Production deployment |
| `render.env` | **Render.com deployment** | Deploying to Render.com |
| `.env.api_keys` | **API keys only** | Testing with specific API keys |

## 🔧 Required Environment Variables

### MiniMax API (CRITICAL)
```bash
MINIMAX_API_KEY=your_jwt_token_here
MINIMAX_GROUP_ID=your_group_id_here
MINIMAX_MODEL=speech-02-hd
```

### Database
```bash
DATABASE_URL=sqlite:///./odiadev_tts.db  # Local
# OR
DATABASE_URL=postgresql://user:pass@host:port/db  # Production
```

### Security
```bash
SECRET_KEY=your_secret_key_here
ADMIN_API_KEY=your_admin_api_key_here
ENFORCE_AUTH=true  # Production
ENFORCE_AUTH=false  # Development
```

## 🚀 Quick Commands

### Start Local Development
```bash
# Load .env and start server
python -m uvicorn src.main:app --reload --host 0.0.0.0 --port 8000
```

### Start with Docker
```bash
# Use Docker environment
cp .env.docker .env
docker-compose up
```

### Test API Keys
```bash
# Test with specific API key
python test_env_api_keys.py
```

## 🔐 Security Notes

1. **Never commit `.env` files** to version control
2. **Generate new keys** for production
3. **Use strong secrets** (32+ characters)
4. **Rotate API keys** regularly

## 🛠️ Troubleshooting

### Common Issues

1. **"Module not found" errors**
   - Check if you're in the right directory
   - Verify Python path includes `src/`

2. **"Database connection failed"**
   - Check `DATABASE_URL` format
   - Ensure database file exists (SQLite) or server is running (PostgreSQL)

3. **"Authentication failed"**
   - Verify `API_KEY_*` values
   - Check `ENFORCE_AUTH` setting

4. **"MiniMax API error"**
   - Verify `MINIMAX_API_KEY` is valid
   - Check `MINIMAX_GROUP_ID` matches your account

### Debug Mode
```bash
# Enable debug logging
export LOG_LEVEL=DEBUG
export DEBUG=true
```

## 📊 Environment Validation

Run this to validate your environment:
```bash
python -c "
import os
from dotenv import load_dotenv
load_dotenv()

required_vars = ['MINIMAX_API_KEY', 'MINIMAX_GROUP_ID', 'DATABASE_URL']
missing = [var for var in required_vars if not os.getenv(var)]
print('✅ All required variables set' if not missing else f'❌ Missing: {missing}')
"
```

## 🔄 Environment Switching

### Development → Production
```bash
# Backup current .env
cp .env .env.backup

# Switch to production template
cp .env.production .env
# Edit .env with production values
```

### Production → Development
```bash
# Restore development environment
cp .env.backup .env
```

## 📝 Notes

- All environment files are **templates** - customize as needed
- **API keys are pre-generated** for testing (not secure for production)
- **Database URLs** should be updated for your specific setup
- **Rate limits** can be adjusted based on your needs