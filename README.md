# houseappfactory

**Overview**
houseappfactory is a Go-based CLI that orchestrates a security-first application ecosystem (ingress/egress, CI/CD, logging, automated tests). This repository contains a starter project, CI/CD pipeline examples, secrets integration examples, observability configs, and curriculum artifacts.

**Audience**
Software engineers new to Go.

**Goals**
- Learn Go and TDD workflows.
- Build a Cobra-based CLI.
- Integrate HashiCorp Vault for secrets.
- Persist data in Postgres.
- Use Jenkins for CI/CD.
- Add Prometheus/Grafana observability.
- Harden the system with static analysis and dependency scanning.

## Quick Start

### Prerequisites
- Go 1.20+ installed
- Docker and Docker Compose
- Jenkins (for CI)
- HashiCorp Vault (OSS)
- Postgres
- golang-migrate (optional for migrations)

### Local dev (quick)
1. Clone repo
2. `cd houseappfactory-starter`
3. `go test ./...`
4. `go run ./cmd/houseappfactory`

### Structure
- `cmd/houseappfactory` CLI entrypoint
- `internal/cli` Cobra commands
- `internal/config` configuration loader
- `migrations` SQL migrations
- `ci` Jenkinsfile and pipeline docs

## TDD Guidance
Follow strict TDD: write failing tests, implement minimal code, refactor. Use `go test` and `go test -cover` frequently.

## Security Notes
- Use Vault for secrets; never store secrets in repo.
- Run `gosec` and `staticcheck` in CI.
- Use least-privilege Vault policies and Jenkins credentials store.

## Artifacts
See the root of this repo for Jenkinsfile, Dockerfile, Vault policy, Prometheus/Grafana configs, and assessment rubrics.
