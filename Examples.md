### Obfuscating a path

In this example and the ones following it, we will obfuscate
the path to `calc.exe` on Windows. Feel free to test them out
by pasting them in a windows terminal following an ampersand.

```sh
envy-rs 'C:\Windows\System32\calc.exe'
```

```
(("${env:*oms*}"[0..20]-join'')+"alc.exe")
(("${env:coms*}"[0..20]-join'')+"alc.exe")
"c:\"+("${env:o?}"[0..6]-join'')+"\system32\calc.exe"
(("${env:p?t?}"[31..50]-join'')+"calc.exe")
"${env:wi*}\system32\calc.exe"
(("${env:d*}"[0..19]-join'')+"calc.exe")
(("${env:c?m?p*}"[0..20]-join'')+"alc.exe")
--{SNIP}--
```

### Using a target length

By default, the target length for the globbing disabled, meaning
all possible payloads will be displayed. When a target length is
set using the `--target-length` or `-n` flag to some `n`, only
payloads that are at most `n` characters will be displayed. 

```sh
envy-rs 'C:\Windows\System32\calc.exe' --target-length 30
```

```
"${env:wi*}\system32\calc.exe"
"${env:w*r}\system32\calc.exe"
"${env:*ir}\system32\calc.exe"
"${env:s*t}\system32\calc.exe"
"${env:*ot}\system32\calc.exe"
--{SNIP}--
```

### Using a custom number of threads

Envy will use 4 threads as a default but this can be modified using
the `-t` or the `--threads` flag. Unlike the golang version, this uses
1:1 thread mapping instead of coroutines.

```sh
envy-rs 'C:\Windows\System32\calc.exe' --threads 6
```

We get the same output, just faster 😉.

### Output generated payloads to a file

Envy will default to standard output for writing the generated payloads
but we can ask it to output to a file by passing a filename to the `-o` or
the `--output` flag.

```sh
envy-rs 'C:\Windows\System32\calc.exe' --output payloads.log
```

### Using a custom environment map

Envy will default to using its builtin map of environment variables and identifiers.
You can [create a custom environment map](https://github.com/lavafroth/envy-rs/wiki/Custom-Environment-Map) which can
be supplied through the `-e` or the `--environment-map` flag. 

```sh
envy-rs 'C:\Windows\System32\calc.exe' --environment-map your_custom_env.yaml
```
