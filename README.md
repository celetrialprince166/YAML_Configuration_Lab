# YAML Configuration Lab - Advanced Application Configuration

## Learning Objectives

This lab demonstrates how to construct well-formed configuration files using YAML and JSON syntax. By completing this exercise, you will:

- Understand YAML syntax and structure comprehensively
- Learn to create valid YAML configuration files with all data types
- Recognize and use various YAML data types (strings, numbers, booleans, null, arrays, dictionaries)
- Work with complex nested structures (arrays of dictionaries, nested dictionaries)
- Apply proper indentation and formatting practices
- Understand advanced YAML features (anchors, aliases, multi-line strings)
- Convert YAML to JSON format
- Validate configuration files for correctness

## Overview

This lab contains an advanced web application configuration file written in YAML format. YAML (YAML Ain't Markup Language) is a human-readable data serialization standard commonly used for:

- Infrastructure-as-Code (IaC) templates
- CI/CD pipeline configurations
- Application configuration files
- Docker Compose files
- Kubernetes manifests
- Ansible playbooks

## File Structure

### app-config.yaml

The configuration file is organized into sections demonstrating different YAML concepts and data types:

1. **Basic Data Types Section**: Strings, numbers, booleans, and null values
2. **Collections: Arrays/Lists**: Different array syntax styles (block and inline)
3. **Collections: Dictionaries/Maps**: Key-value pairs and nested structures
4. **Complex Structures**: Arrays of dictionaries, mixed nested structures
5. **Advanced Features**: YAML anchors, aliases, and merge keys

## YAML Data Types Demonstrated

### Basic Data Types

1. **Strings**
   - Simple strings: `name: my-web-app`
   - Quoted strings: `version: "2.5.1"`
   - Multi-line strings (literal block scalar `|`): Preserves line breaks
   - Folded strings (folded block scalar `>`): Converts line breaks to spaces
   - Empty strings: `""`

2. **Numbers**
   - Integers (positive and negative): `8080`, `-500`
   - Floats/Decimals: `3.14159`, `-45.67`
   - Scientific notation: `1.5e+10`
   - Hexadecimal: `0xFF`
   - Octal: `0644`

3. **Booleans**
   - Standard: `true`, `false`
   - Alternative forms: `yes`/`no`, `on`/`off`

4. **Null Values**
   - Explicit: `null`
   - Alternative: `~` (tilde)
   - Empty: `""` (empty string, different from null)

### Collection Data Types

5. **Arrays/Lists**
   - Block style (hyphen notation):
     ```yaml
     features:
       - item1
       - item2
     ```
   - Inline style (square brackets): `[item1, item2, item3]`
   - Arrays of mixed types
   - Nested arrays (multi-dimensional)

6. **Dictionaries/Maps**
   - Block style:
     ```yaml
     server:
       host: localhost
       port: 8080
     ```
   - Inline style (curly braces): `{host: localhost, port: 8080}`
   - Nested dictionaries (multi-level structures)

7. **Complex Structures**
   - Arrays of dictionaries (lists of objects)
   - Dictionaries containing arrays
   - Mixed nested structures combining all data types

### Advanced Features

8. **YAML Anchors and Aliases**
   - Anchors (`&anchor_name`): Define reusable blocks
   - Aliases (`*alias_name`): Reference anchor content
   - Merge keys (`<<: *alias_name`): Merge anchor into current mapping

## Key YAML Concepts

- **Indentation**: YAML uses spaces (not tabs) for indentation - typically 2 spaces per level
- **Comments**: Lines starting with `#` are comments and are ignored by the parser
- **Key-Value Pairs**: Format is `key: value` with a colon and space
- **Hierarchical Structure**: Nested objects are created through indentation levels
- **Block vs Inline**: Both arrays and dictionaries can be written in block style (multi-line) or inline style (single line)
- **Type Flexibility**: YAML automatically infers types, but you can use quotes to force string interpretation

## Configuration Sections Explained

### Basic Data Types
Demonstrates fundamental YAML data types with various representations and syntax options.

### Collections
Shows how to create and structure arrays and dictionaries in different styles, including nested structures.

### Complex Structures
Real-world examples including user configurations, API endpoints, monitoring settings, and cache configurations with mixed data types.

### Advanced Features
Demonstrates YAML's powerful reuse features using anchors and aliases to reduce duplication in configuration files.

## Validation

To validate your YAML file, you can use:

- **Online validators**: 
  - [yamlvalidator.com](https://yamlvalidator.com)
  - [yamlchecker.com](https://yamlchecker.com)
- **Command-line tools**: 
  - `yamllint` - Lints YAML files for errors and style
  - `yq` - Command-line YAML processor
  - `python -c "import yaml; yaml.safe_load(open('app-config.yaml'))"` - Python validation
- **JSON converters**: Online tools or `yq` command-line utility to convert YAML to JSON

## Additional Files

- **app-config.json**: JSON equivalent of the YAML configuration file
- **app-config.yaml**: Advanced YAML configuration file with comprehensive data type examples
- **env.example**: Template file showing all required environment variables (copy to `.env` and fill in values)
- **.gitignore**: Ensures sensitive files like `.env` are not committed to version control

## Best Practices

1. **Indentation**: Use consistent indentation (2 or 4 spaces, never tabs)
2. **Validation**: Always validate configuration files before deployment
3. **Comments**: Use comments to document important configuration choices and data types
4. **Security**: **NEVER** store passwords, API keys, or secrets in plain text - use environment variables or secrets management
5. **Naming**: Follow consistent naming conventions (snake_case, kebab-case, or camelCase)
6. **Structure**: Organize configuration logically with clear section headers
7. **Reusability**: Use anchors and aliases for repeated values to maintain consistency
8. **Readability**: Prefer block style for complex structures, inline style for simple ones
9. **Type Clarity**: Use quotes when type ambiguity might occur
10. **Version Control**: Track configuration changes in version control systems

## Data Type Quick Reference

| YAML Syntax | Type | Example |
|------------|------|---------|
| Unquoted text | String | `name: my-app` |
| Quoted text | String | `version: "1.0"` |
| Number | Integer/Float | `port: 8080` or `pi: 3.14` |
| `true`/`false` | Boolean | `enabled: true` |
| `null` or `~` | Null | `value: null` |
| `- item` | Array (block) | List items with hyphens |
| `[item1, item2]` | Array (inline) | Square bracket notation |
| `key: value` | Dictionary | Key-value pairs with colon |
| `{key: value}` | Dictionary (inline) | Curly brace notation |
| `\|` | Multi-line string | Literal block scalar |
| `>` | Folded string | Folded block scalar |
| `&anchor` | Anchor | Define reusable block |
| `*alias` | Alias | Reference anchor |
| `<<: *alias` | Merge key | Merge anchor content |

## Security Best Practices

### ⚠️ **CRITICAL: Never Store Secrets in Configuration Files**

This configuration file demonstrates proper security practices by using environment variable references instead of hardcoded secrets.

### What Should Be Protected?

- **Passwords**: Database passwords, API keys, service account credentials
- **Personal Information (PII)**: Email addresses, user data
- **Tokens**: Authentication tokens, session keys, OAuth secrets
- **Certificates**: Private keys, SSL certificates
- **Connection Strings**: Full database connection strings with credentials

### Recommended Approaches

1. **Environment Variables** (Used in this example)
   ```yaml
   password: ${DB_PASSWORD}  # Reference to environment variable
   ```
   - Set via: `export DB_PASSWORD=secret123` (Linux/Mac) or `$env:DB_PASSWORD="secret123"` (PowerShell)
   - Use `.env` files (but add `.env` to `.gitignore`!)

2. **Secrets Management Tools**
   - **HashiCorp Vault**: Centralized secrets management
   - **AWS Secrets Manager**: Cloud-native secrets storage
   - **Azure Key Vault**: Microsoft Azure secrets management
   - **Kubernetes Secrets**: For containerized applications
   - **Docker Secrets**: For Docker Swarm deployments

3. **Configuration Management**
   - Use separate config files for different environments (dev, staging, prod)
   - Never commit production secrets to version control
   - Use CI/CD pipeline secrets/variables
   - Rotate secrets regularly

### Where to Define Environment Variables

Environment variables can be defined in several ways:

#### 1. **Using `.env` File (Recommended for Development)**

A template file `env.example` is provided in this repository. To use it:

1. Copy the example file:
   ```bash
   # Linux/Mac
   cp env.example .env
   
   # Windows PowerShell
   Copy-Item env.example .env
   ```

2. Edit `.env` and fill in your actual values:
   ```bash
   DB_PRIMARY_PASSWORD=your_actual_password
   DB_REPLICA_PASSWORD=your_actual_readonly_password
   # ... etc
   ```

3. Load the `.env` file in your application (most frameworks do this automatically)

**Note:** The `.env` file is already in `.gitignore` to prevent accidental commits.

#### 2. **System Environment Variables**

**Linux/Mac (Bash/Zsh):**
```bash
export DB_PRIMARY_USERNAME=admin
export DB_PRIMARY_PASSWORD=your_secure_password
export DB_REPLICA_USERNAME=readonly
export DB_REPLICA_PASSWORD=your_readonly_password
export USER_1_EMAIL=john@example.com
export USER_2_EMAIL=jane@example.com
export USER_3_EMAIL=bob@example.com
export NOTIFICATION_EMAIL_1=devops@example.com
export NOTIFICATION_EMAIL_2=oncall@example.com
```

To make them persistent, add to `~/.bashrc` or `~/.zshrc`:
```bash
echo 'export DB_PRIMARY_PASSWORD=your_password' >> ~/.bashrc
```

**Windows PowerShell:**
```powershell
$env:DB_PRIMARY_USERNAME="admin"
$env:DB_PRIMARY_PASSWORD="your_secure_password"
$env:DB_REPLICA_USERNAME="readonly"
$env:DB_REPLICA_PASSWORD="your_readonly_password"
$env:USER_1_EMAIL="john@example.com"
$env:USER_2_EMAIL="jane@example.com"
$env:USER_3_EMAIL="bob@example.com"
$env:NOTIFICATION_EMAIL_1="devops@example.com"
$env:NOTIFICATION_EMAIL_2="oncall@example.com"
```

To make them persistent in PowerShell, add to your PowerShell profile:
```powershell
[System.Environment]::SetEnvironmentVariable("DB_PRIMARY_PASSWORD", "your_password", "User")
```

**Windows Command Prompt:**
```cmd
set DB_PRIMARY_PASSWORD=your_secure_password
set DB_REPLICA_PASSWORD=your_readonly_password
```

#### 3. **Docker/Docker Compose:**
```yaml
environment:
  - DB_PRIMARY_USERNAME=${DB_PRIMARY_USERNAME}
  - DB_PRIMARY_PASSWORD=${DB_PRIMARY_PASSWORD}
  - DB_REPLICA_USERNAME=${DB_REPLICA_USERNAME}
  - DB_REPLICA_PASSWORD=${DB_REPLICA_PASSWORD}
```

Or use an `env_file`:
```yaml
env_file:
  - .env
```

#### 4. **CI/CD Pipelines**

Set environment variables in your CI/CD platform:
- **GitHub Actions**: Repository Settings → Secrets
- **GitLab CI**: Settings → CI/CD → Variables
- **Jenkins**: Manage Jenkins → Configure System → Global Properties
- **Azure DevOps**: Pipelines → Library → Variable Groups

### What's Safe to Store in Config Files?

✅ Non-sensitive configuration:
- Port numbers
- Hostnames (without credentials)
- Feature flags
- Timeout values
- Log levels
- Application metadata

❌ Never store:
- Passwords
- API keys
- Private keys
- Tokens
- Personal data (emails, names in production)
