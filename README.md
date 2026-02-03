# Ansible Role: pg_recovery_check

Ansible role to install and configure pg_recovery_check, a PostgreSQL health check utility for HAProxy and load balancers.

## Requirements

- Ansible 2.9 or higher
- Target system: Linux (Ubuntu, Debian, RHEL/Rocky/AlmaLinux)
- PostgreSQL server (local or remote)

## Role Variables

### Installation Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `pg_recovery_check_install_dir` | `/opt/pg_recovery_check` | Installation directory |
| `pg_recovery_check_binary_local_path` | `""` | Local path to binary (overrides URL) |
| `pg_recovery_check_binary_url` | `""` | URL to download binary from |

### PostgreSQL Connection

| Variable | Default | Description |
|----------|---------|-------------|
| `pg_recovery_check_user` | `haproxy` | PostgreSQL username |
| `pg_recovery_check_password` | `""` | PostgreSQL password (empty for no password) |
| `pg_recovery_check_host` | `localhost` | PostgreSQL server host |
| `pg_recovery_check_port` | `5432` | PostgreSQL server port |
| `pg_recovery_check_dbname` | `postgres` | Database name to connect to |
| `pg_recovery_check_sslmode` | `disable` | SSL mode (disable/require/verify-ca/verify-full) |
| `pg_recovery_check_timeout` | `2s` | Connection timeout |

### Behavior Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `pg_recovery_check_mode` | `silent` | Output mode: silent/screen/smart/debug |
| `pg_recovery_check_argmode` | `default` | Argument mode: default/haproxy |
| `pg_recovery_check_statedir` | `/var/run/pg_recovery_check` | State directory for smart mode |

### File Permissions

| Variable | Default | Description |
|----------|---------|-------------|
| `pg_recovery_check_owner` | `root` | File owner |
| `pg_recovery_check_group` | `root` | File group |
| `pg_recovery_check_binary_mode` | `0755` | Binary file permissions |
| `pg_recovery_check_config_mode` | `0644` | Config file permissions |

## Dependencies

None.

## Example Playbook

### Basic Installation with Local Binary

```yaml
---
- name: Install pg_recovery_check
  hosts: haproxy_servers
  become: yes
  roles:
    - role: pg_recovery_check
      vars:
        pg_recovery_check_binary_local_path: "/path/to/pg_recovery_check"
        pg_recovery_check_user: "haproxy"
        pg_recovery_check_host: "192.168.1.10"
        pg_recovery_check_dbname: "postgres"
```

### Installation with URL Download

```yaml
---
- name: Install pg_recovery_check from URL
  hosts: haproxy_servers
  become: yes
  roles:
    - role: pg_recovery_check
      vars:
        pg_recovery_check_binary_url: "https://example.com/releases/pg_recovery_check-linux-amd64"
        pg_recovery_check_user: "haproxy"
        pg_recovery_check_password: "secret123"
        pg_recovery_check_host: "db.example.com"
        pg_recovery_check_sslmode: "require"
```

### HAProxy Integration with Smart Mode

```yaml
---
- name: Install pg_recovery_check for HAProxy
  hosts: haproxy_servers
  become: yes
  roles:
    - role: pg_recovery_check
      vars:
        pg_recovery_check_binary_local_path: "./pg_recovery_check"
        pg_recovery_check_mode: "smart"
        pg_recovery_check_argmode: "haproxy"
        pg_recovery_check_statedir: "/var/run/pg_recovery_check"
        pg_recovery_check_owner: "haproxy"
        pg_recovery_check_group: "haproxy"
```

## HAProxy Configuration Example

Add to your HAProxy configuration:

```
backend postgres_primary
    option httpchk
    http-check send-state
    server pg1 192.168.1.10:5432 check port 5433 inter 2000 rise 2 fall 3 \
        external-check command /opt/pg_recovery_check/pg_recovery_check

backend postgres_standby
    option httpchk
    http-check send-state
    server pg2 192.168.1.11:5432 check port 5433 inter 2000 rise 2 fall 3 \
        external-check command /opt/pg_recovery_check/pg_recovery_check
```

## Usage Modes

- **silent**: Exit code only (0=primary, 1=standby, 2=error)
- **screen**: Human-readable output
- **smart**: Outputs last known state even on connection failure
- **debug**: Detailed diagnostic output

## PostgreSQL User Setup

Create a monitoring user on your PostgreSQL server:

```sql
CREATE USER haproxy WITH PASSWORD NULL;
GRANT CONNECT ON DATABASE postgres TO haproxy;
-- For PostgreSQL 10+:
GRANT pg_monitor TO haproxy;
-- Or for older versions:
GRANT SELECT ON pg_stat_replication TO haproxy;
```

## License

MIT

## Author Information

This role was created for deploying the pg_recovery_check utility.
