# Training Log Backend

A Rust-based backend application for managing rowing training data.

## Quick Start

If you already have all prerequisites installed:

```bash
# 1. Start Docker runtime (macOS only)
colima start

# 2. Set up environment
cp .env.example .env

# 3. Start database
docker-compose up -d

# 4. Run application
cargo run

# 5. Test
curl http://127.0.0.1:3000/health
```

## Technology Stack

- **Web Framework**: [Axum](https://github.com/tokio-rs/axum) - Modern, ergonomic web framework
- **Async Runtime**: [Tokio](https://tokio.rs/) - Asynchronous runtime for Rust
- **Database**: PostgreSQL with [SQLx](https://github.com/launchbadge/sqlx) - Async PostgreSQL driver with compile-time query verification
- **Serialization**: [Serde](https://serde.rs/) - For JSON and CSV handling
- **Logging**: [Tracing](https://github.com/tokio-rs/tracing) - Structured logging

## Prerequisites

### Required Software

- **Rust** (latest stable version)
- **Docker** (for containerized PostgreSQL)
- **Docker Compose** (for managing Docker services)
- **Colima** (macOS only - Docker runtime)

### Installation Instructions

#### macOS

```bash
# Install Homebrew if not already installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env

# Install Colima (Docker runtime for macOS)
brew install colima

# Install Docker CLI
brew install docker

# Install Docker Compose
brew install docker-compose

# Start Colima
colima start
```

#### Linux

```bash
# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env

# Install Docker (Ubuntu/Debian)
sudo apt-get update
sudo apt-get install docker.io docker-compose

# Start Docker service
sudo systemctl start docker
sudo systemctl enable docker
```

#### Verify Installation

```bash
# Check Rust
rustc --version
cargo --version

# Check Docker
docker --version

# Check Docker Compose
docker-compose --version

# Check Colima (macOS only)
colima status
```

## Getting Started

### 1. Ensure Docker Runtime is Running

**macOS (using Colima):**
```bash
# Start Colima if not already running
colima start

# Verify it's running
colima status
```

**Linux:**
```bash
# Ensure Docker service is running
sudo systemctl status docker
```

### 2. Set up environment variables

Copy the example environment file and adjust as needed:

```bash
cp .env.example .env
```

The default configuration uses:
- Application host: `127.0.0.1`
- Application port: `3000`
- Database: PostgreSQL on `localhost:5432`

### 3. Start PostgreSQL with Docker Compose

Start the PostgreSQL database:

```bash
docker-compose up -d
```

This will:
- Start PostgreSQL 16 in a container
- Expose it on port 5432
- Create a database named `training_log`
- Set up persistent storage for data

Check that the database is running:

```bash
docker-compose ps
```

To view logs:

```bash
docker-compose logs -f postgres
```

### 4. Build and run the application

Install dependencies and build the project:

```bash
cargo build
```

Run the application:

```bash
cargo run
```

The server will start on `http://127.0.0.1:3000`.

**Expected output:**
```
INFO training_log_backend::db: Connecting to database...
INFO training_log_backend::db: Database connection established
INFO training_log_backend: Starting server on 127.0.0.1:3000
```

### 5. Test the health endpoint

```bash
curl http://127.0.0.1:3000/health
```

Expected response:
```json
{
  "status": "healthy",
  "database": "healthy"
}
```

## Development

### Running in development mode

For development with auto-reload, you can use `cargo-watch`:

```bash
# Install cargo-watch
cargo install cargo-watch

# Run with auto-reload
cargo watch -x run
```

### Running in background

To run the application in the background:

```bash
# Start the application in background
cargo run &

# Save the process ID
echo $! > app.pid

# Stop the application later
kill $(cat app.pid)
rm app.pid
```

### Managing the database

**Stop the database:**
```bash
docker-compose down
```

**Stop and remove database data:**
```bash
docker-compose down -v
```

**Restart the database:**
```bash
docker-compose restart
```

**View database logs:**
```bash
docker-compose logs -f postgres
```

**Connect to the database:**
```bash
# Using psql in the container
docker-compose exec postgres psql -U training_user -d training_log

# Or using psql on your local machine (if installed)
psql postgresql://training_user:training_password@localhost:5432/training_log
```

### Stopping Everything

**Stop the application:**
- Press `Ctrl+C` if running in foreground
- Or kill the process if running in background

**Stop Colima (macOS):**
```bash
colima stop
```

**Stop Docker (Linux):**
```bash
sudo systemctl stop docker
```

## Project Structure

```
.
├── src/
│   ├── main.rs           # Application entry point
│   ├── db.rs             # Database connection and health checks
│   └── routes/
│       ├── mod.rs        # Route module declarations
│       └── health.rs     # Health check endpoint
├── Cargo.toml            # Rust dependencies
├── docker-compose.yml    # PostgreSQL service definition
└── .env.example          # Environment variables template
```

## API Endpoints

### Health Check

**GET** `/health`

Returns the health status of the application and database.

**Response**:
```json
{
  "status": "healthy",
  "database": "healthy"
}
```

Status codes:
- `200 OK` - Application and database are healthy
- `503 Service Unavailable` - Database is unhealthy

## Future Endpoints

The following endpoints will be implemented:

- `POST /upload/nk` - Upload NK (Nielsen-Kellerman) CSV files
- `POST /upload/rp` - Upload RowPro JSON files

## Troubleshooting

### Docker daemon not running

**Error:** `Cannot connect to the Docker daemon at unix:///var/run/docker.sock`

**Solution (macOS):**
```bash
colima start
```

**Solution (Linux):**
```bash
sudo systemctl start docker
```

### Port 5432 already in use

**Error:** `Bind for 0.0.0.0:5432 failed: port is already allocated`

**Solution:** Another PostgreSQL instance is running on port 5432
```bash
# Option 1: Stop other PostgreSQL instances
# On macOS with Homebrew:
brew services stop postgresql

# Option 2: Change the port in docker-compose.yml
# Edit the ports section to use a different port, e.g., "5433:5432"
```

### Database connection refused

**Error:** `Connection refused` when connecting to database

**Solution:**
```bash
# Wait for PostgreSQL to fully start
docker-compose logs -f postgres

# Look for: "database system is ready to accept connections"

# Or check the health status
docker-compose ps
```

### Compilation errors with SQLx

**Error:** SQLx compile-time verification failures

**Solution:** Ensure the database is running during compilation
```bash
# Start database first
docker-compose up -d

# Wait a few seconds for it to be ready
sleep 5

# Then compile
cargo build
```

### Colima won't start

**Error:** Various Colima startup errors

**Solution:**
```bash
# Stop and delete existing instance
colima stop
colima delete

# Start fresh
colima start
```

## Notes

- The Rust application runs outside of Docker for faster development iteration
- Only the PostgreSQL database runs in Docker via docker-compose
- SQLx requires the database to be running for compile-time query verification
- On macOS, Colima must be running before using docker-compose commands
- Database credentials are in `.env` for local development only - never commit production credentials
- The `.env` file is gitignored to prevent accidental credential commits
