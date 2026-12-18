# Security Configuration Setup

## Django SECRET_KEY Configuration

The `SECRET_KEY` has been removed from hardcoding and now requires environment variable configuration.

### Setup Instructions

#### 1. Generate a Secret Key

Run this command to generate a secure secret key:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

This will output something like: `django-insecure-x2#5w@6q8$9*1@2#3$4%5^6&7*8(9)0`

#### 2. Set the Environment Variable

**Option A: Using a .env file (Development)**

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and add your generated secret key:
   ```
   DJANGO_SECRET_KEY=your-generated-secret-key-here
   ```

3. Install python-dotenv if not already installed:
   ```bash
   pip install python-dotenv
   ```

4. Load environment variables in your application startup or use:
   ```bash
   export $(cat .env | xargs)
   ```

**Option B: Direct Environment Variable (Production)**

Set the environment variable directly in your system/container:

```bash
export DJANGO_SECRET_KEY="your-generated-secret-key-here"
```

Or in Docker:
```dockerfile
ENV DJANGO_SECRET_KEY="your-generated-secret-key-here"
```

Or in docker-compose.yml:
```yaml
environment:
  - DJANGO_SECRET_KEY=your-generated-secret-key-here
```

#### 3. Run the Application

```bash
python manage.py runserver
```

If `DJANGO_SECRET_KEY` is not set, you'll get a clear error message:
```
ValueError: DJANGO_SECRET_KEY environment variable is not set. 
Please set it before running the application.
```

### Security Best Practices

1. **Never commit `.env` files** - Add `.env` to `.gitignore`:
   ```
   .env
   .env.local
   *.txt
   pass.txt
   ```

2. **Use `.env.example`** - Commit this file without sensitive values to show structure

3. **Rotate keys regularly** - Especially in production environments

4. **Use different keys for different environments** - Dev, staging, and production should have different keys

5. **Store securely in production** - Use:
   - AWS Secrets Manager
   - HashiCorp Vault
   - Azure Key Vault
   - Kubernetes Secrets
   - Environment variables from your hosting provider

### Verification

To verify the configuration is working:

```bash
python manage.py shell
>>> from django.conf import settings
>>> print(f"SECRET_KEY is set: {bool(settings.SECRET_KEY)}")
>>> print(f"SECRET_KEY starts with: {settings.SECRET_KEY[:20]}...")
```

You should see output confirming the SECRET_KEY is loaded.
