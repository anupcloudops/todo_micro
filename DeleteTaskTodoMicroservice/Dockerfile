# Use official Python image
FROM python:3.9

# Set working directory
WORKDIR /app

# Copy application files
COPY . .

# Update package list
RUN apt-get update

# Install curl
RUN apt-get install -y curl

# Install gnupg
RUN apt-get install -y gnupg

# Install certificates
RUN apt-get install -y ca-certificates

# Install ODBC dependencies
RUN apt-get install -y unixodbc

RUN apt-get install -y unixodbc-dev

# Add Microsoft GPG key
RUN curl -fsSL https://packages.microsoft.com/keys/microsoft.asc \
    | gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg

# Add Microsoft repository
RUN echo "deb [arch=amd64 signed-by=/usr/share/keyrings/microsoft-prod.gpg] https://packages.microsoft.com/debian/12/prod bookworm main" \
    > /etc/apt/sources.list.d/mssql-release.list

# Update package list
RUN apt-get update

# Install Microsoft ODBC Driver 18
RUN ACCEPT_EULA=Y apt-get install -y msodbcsql18

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Expose FastAPI port
EXPOSE 8000

# Start FastAPI
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]