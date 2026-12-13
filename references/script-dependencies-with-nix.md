---
type: Reference
date: 2026-10-25
tags: [ website, reference, python, nix ]
url: https://entropicthoughts.com/python-dependencies-with-nix
---

# Script dependencies with Nix

A blog post with examples on how to use the script writers in [[nix-packages]].

Here is the [[python]] example:

```nix
packages = forAllSystems (pkgs: {
        # Create executable from Python script.
        default = pkgs.writers.writePython3Bin "readarticle" {
          # Make system dependencies available.
          makeWrapperArgs = [
            "--prefix" "PATH" ":" (pkgs.lib.makeBinPath [
              pkgs.alsa-utils
            ])
          ];
          # Make libraries available.
          libraries = [
            pkgs.python3Packages.requests
            pkgs.python3Packages.trafilatura
          ];
        } (builtins.readFile ./main.py);
      });
```

## References

<https://entropicthoughts.com/python-dependencies-with-nix>
