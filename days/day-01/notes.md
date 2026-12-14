# Day 1 – Docker Image Optimization & Security Hardening

| | |
|---|---|
| **Project** | Claims Application |
| **Activity** | Docker Image Optimization |
| **Status** | ✅ Optimization Completed |

---

## 1. Repository Setup

- Forked the original GitHub repository into my GitHub account.
- Cloned the forked repository to my local development environment.
- Navigated to the project directory containing the Dockerfile.
- Reviewed the existing Dockerfile and identified opportunities for image size optimization.
- Checked the initial Docker image size to establish a baseline for comparison.

## 2. Baseline Docker Image Build

Built the initial Docker image using the existing Dockerfile without applying any optimizations.

**Command:**

```bash
docker build -t claims-app:latest .
```

**Initial Docker Image Details:**

| Property | Value |
|---|---|
| Image Name | `claims-app:latest` |
| Image ID | `33d6d500be61` |
| Image Size | 1.75 GB |
| Disk Usage | 456 MB |

## 3. Dockerfile Optimization & Security Improvements

Implemented the following changes to optimize the Docker image and improve container security.

### 3.1 Multi-Stage Build

- Introduced a multi-stage Docker build process.
- Separated the application build environment from the runtime environment.
- Kept build-time dependencies out of the final production image.
- Included only the necessary runtime components.
- Significantly reduced the final Docker image size.

### 3.2 Non-Root User Configuration

- Configured the container to run using a dedicated non-root user.
- Avoided running the application with root-level privileges.
- Reduced potential security risks associated with running containers as root.
- Improved container security by following Docker security best practices.

### 3.3 Selective File Copying

- Optimized Dockerfile `COPY` instructions.
- Included only the application files and dependencies required for execution.
- Excluded unnecessary development files and build artifacts.
- Reduced the overall image footprint.

## 4. Optimized Docker Image Build

After implementing the Dockerfile optimizations and security improvements, rebuilt the Docker image using the same image name and tag.

**Command:**

```bash
docker build -t claims-app:latest .
```

**Optimized Docker Image Details:**

| Property | Value |
|---|---|
| Image Name | `claims-app:latest` |
| Image ID | `f824d5d62588` |
| Image Size | 252 MB |
| Disk Usage | 60.6 MB |

## 5. Before vs. After Comparison

Compared the original Docker image with the optimized Docker image.

| Metric | Before Optimization | After Optimization |
|---|---|---|
| Image Name | `claims-app:latest` | `claims-app:latest` |
| Image ID | `33d6d500be61` | `f824d5d62588` |
| Image Size | 1.75 GB | 252 MB |
| Disk Usage | 456 MB | 60.6 MB |

### Image Size Reduction

> **~85.6% smaller**: reduced from **1.75 GB** to **252 MB**.

- **Original image size:** 1.75 GB
- **Optimized image size:** 252 MB
- **Space saved:** ~1.5 GB
- **Overall image size reduction:** ~85.6%


