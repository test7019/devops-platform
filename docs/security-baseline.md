# CI/CD security baseline

Applies to every workflow in this repo.

1. Least privilege. The workflow default is read-only. A job asks only for the write scopes it needs.
2. Third-party actions are pinned to a full commit SHA, with the version in a comment. Branches such as `master` or `main` are never used as a ref.
3. Only scanned artifacts are published. A scan must run on the exact artifact that will be pushed.
4. Every accepted vulnerability has an owner, a reason, a ticket and an expiry date.
5. Logs must show which artifact each step used (tag, digest or image ID).

## Approved actions

Reviewed by the platform team. Workflows may use only these exact commits.

- `actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4`
- `actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02 # v4`
- `actions/download-artifact@d3f86a106a0bac45b974a628896c90dbdf5c8093 # v4`
- `docker/setup-buildx-action@8d2750c68a42422c14e847fe6c8ac0403b4cbd6f # v3`
- `docker/build-push-action@10e90e3645eae34f1e60eeb005ba3a3d33f178e8 # v6`
- `docker/login-action@c94ce9fb468520275223c153574b00df6fe4bcc9 # v3`
- `docker/setup-qemu-action@c7c53464625b32c7a7e944ae62b3e17d2b600130 # v3`
- `aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0`
