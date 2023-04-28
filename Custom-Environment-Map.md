To use a custom environment map file for envy-rs, it must be in the
[YAML](https://yaml.org) format. Each entry should be a **value** and it's
children must be the **names of the environment variables** which resolve to
this **value**.

Since many environment variables resolve to the same value, it's meaningful to
group them by their values instead of using simple key-value pairs.

If this sounds confusing, consider this example:

```yaml
# This is the value.
'c:'
    # These are the variables names that resolve to it.
    - homedrive
    - systemdrive
```
