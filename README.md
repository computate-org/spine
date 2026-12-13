# Ansible Collection - computate_org.spine

Documentation for the collection.

# How this collection was initialized

```bash
mkdir -p ~/.ansible/collections/ansible_collections
ansible-galaxy collection init --init-path ~/.ansible/collections/ansible_collections computate_org.spine
```

Update the meta data. 

```bash
cat > ~/.ansible/collections/ansible_collections/computate_org/spine/meta/runtime.yml <<'EOF'
---
requires_ansible: ">=2.15.0"
EOF
```

Generate Ansible Galaxy API token. 

- Visit https://galaxy.ansible.com/ui/token/
- Log in
- Click `Load token`
- Copy the token to the clipboard
- Visit the `Actions secrets and variables` settings for the GitHub repo: https://github.com/computate-org/spine/settings/secrets/actions
- Click `New repository secret`
  - Name: `ANSIBLE_GALAXY_TOKEN`
  - Value: paste your new Ansible Galaxy API token here
  - Click `Add secret`

Set up the GitHub actions. 

```bash
mkdir -p ~/.ansible/collections/ansible_collections/computate_org/spine/.github/workflows && \
cat > ~/.ansible/collections/ansible_collections/computate_org/spine/.github/workflows/release.yml <<'EOF'
name: Release to Ansible Galaxy

on:
  push:
    tags:
      - '*' # Triggers on tags like 1.0.0

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Install Ansible
        run: pip install ansible-core

      - name: Update galaxy.yml version from Git tag
        run: |
          TAG_VERSION=${GITHUB_REF_NAME#v}
          sed -i "s/^version:.*/version: $TAG_VERSION/" galaxy.yml

      - name: Build collection
        run: ansible-galaxy collection build

      - name: Publish collection to Galaxy
        env:
          ANSIBLE_GALAXY_SERVER_LIST: release_galaxy
          ANSIBLE_GALAXY_SERVER_RELEASE_GALAXY_URL: https://galaxy.ansible.com
          ANSIBLE_GALAXY_SERVER_RELEASE_GALAXY_TOKEN: ${{ secrets.ANSIBLE_GALAXY_TOKEN }}
        run: ansible-galaxy collection publish computate_org-spine-*.tar.gz
EOF
```

