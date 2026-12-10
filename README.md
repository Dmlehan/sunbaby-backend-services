# Sun Baby Backend Services (`sunbaby-backend-services`)

Parent repository aggregating the **business domain microservices** for the **Sun Baby English Student Management System** (ITS 2130 – Enterprise Cloud Architecture).

## Git Submodules
| Submodule | Repository | Database / Storage | Port |
|---|---|---|---|
| `sunbaby-student-service` | `https://github.com/Dmlehan/sunbaby-student-service.git` | MySQL 8.0 + GCS | `8081` |
| `sunbaby-payment-service` | `https://github.com/Dmlehan/sunbaby-payment-service.git` | MongoDB + GCS | `8082` |
| `sunbaby-exam-service` | `https://github.com/Dmlehan/sunbaby-exam-service.git` | MongoDB | `8083` |

## Cloning with Submodules
```bash
git clone --recurse-submodules https://github.com/Dmlehan/sunbaby-backend-services.git
```
Or, if already cloned without `--recurse-submodules`:
```bash
git submodule update --init --recursive
```

## Status
Repository and Git submodule structure initialized. Application implementation pending design approval.
