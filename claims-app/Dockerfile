# Stage 1: Build stage
FROM python:3.12-slim AS build
 
WORKDIR /app
 
# Copy only requirements
COPY requirements.txt .
 
# Install dependencies into a separate directory
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt
 
 
# Stage 2: Runtime stage
FROM python:3.12-slim
 
WORKDIR /app
 
# Copy installed dependencies from build stage
COPY --from=build /install /usr/local
 
# Copy only application code
COPY app ./app
COPY scripts ./scripts
 
# Create a non-root user
RUN useradd --create-home appuser
 
# Switch to non-root user
USER appuser
 
# Application port
EXPOSE 8000
 
# Health check
HEALTHCHECK --interval=30s --timeout=3s CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=2)" || exit 1
 
# Start application
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]

