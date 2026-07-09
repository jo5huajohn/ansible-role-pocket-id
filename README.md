# Ansible Role: Pocket

An ansible role that installs Pocket ID via docker compose.

## Requirements

- Docker

## Role Variables

- `pocket_id_dir`: Where to create the Pocket ID directory
- `pocket_id_data_dir`: Where to create the Pocket ID data directory
- `pocket_id_app_url`: The Pocket ID URL
- `pocket_id_trust_proxy`:
- `pocket_id_encryption_key`:
- `pocket_id_puid`:
- `pocket_id_puid`:

## Dependencies

- community.docker

## Example Playbook

```yaml
- hosts: all
  roles:
     - jo5huajohn.pocket-id
```

## License

MIT
