# Run or Deploy Guide

This guide explains how to run the Yahoo Finance API locally and deploy it using Docker Hub.

## Prerequisites
- Python 3.13+
- Docker and Docker Compose
- A Docker Hub account

## Local Development

### Option 1: Python Virtual Environment
1. Activate your virtual environment: `.\venv\Scripts\Activate.ps1` (Windows) or `source venv/bin/activate` (Linux/Mac).
2. Install dependencies: `pip install -r requirements.txt`
3. Set up `.env` with required variables (see main.py startup check for details).
4. Run the app: `python main.py`
5. Access: `http://localhost:5000` (API) or `http://localhost:5000/swagger` (Swagger UI).

### Option 2: Docker Compose (Recommended for Local)
1. Ensure `.env` is set up.
2. Run: `docker-compose up --build`
3. Access: Same as above.

## Deploy to Docker Hub

1. **Build the image**:
   ```
   docker-compose build
   ```

2. **Tag the image** (replace `yourusername` with your Docker Hub username):
   ```
   docker tag yahoo-finance-api yourusername/yahoo-finance-api:latest
   ```

3. **Login to Docker Hub**:
   ```
   docker login
   ```

4. **Push the image**:
   ```
   docker push yourusername/yahoo-finance-api:latest
   ```

## Run from Docker Hub

### Option 1: Docker Run
1. Pull the image: `docker pull yourusername/yahoo-finance-api:latest`
2. Run with env vars (set your secrets):
   ```
   docker run -p 5000:5000 -e Yahoo_Fin_user=your_user -e Yahoo_fin_secret=your_secret -e SECRET_KEY=your_key yourusername/yahoo-finance-api:latest
   ```

### Option 2: Docker Compose (with Remote Image)
Update `docker-compose.yml`:
```yaml
services:
  yahoo-finance-api:
    image: yourusername/yahoo-finance-api:latest
    ports:
      - "5000:5000"
    environment:
      - Yahoo_Fin_user=${Yahoo_Fin_user}
      - Yahoo_fin_secret=${Yahoo_fin_secret}
      - SECRET_KEY=${SECRET_KEY}
```
Then run: `docker-compose up`

## Notes
- Ensure `.env` or env vars are set for authentication.
- For production, use a WSGI server like Gunicorn (already configured).
- Swagger UI is available at `/swagger` for API testing.