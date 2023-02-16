For a custom environment map file to be used with Envy, it must be in the
[YAML](https://yaml.org) format. Each entry should be a **value** and it's
children must be the **names of the environment variables** which resolve to
this **value**.

I admit this is a confusing design choice but since many environment variables
resolve to the same value, it's more efficient to group them by their values
instead of using simple key-value pairs.

For a better idea, consider this example:

```yaml
# This is the value.
'c:'
    # These are the variables names that resolve to it.
    - homedrive
    - systemdrive

```