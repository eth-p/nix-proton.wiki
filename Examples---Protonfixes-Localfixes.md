# Protonfixes Localfixes Examples

## Aniimo

```nix
nix-proton.protonfixes.localfixes.app."4126040" = {
  name = "Aniimo";
  includeGlobalFixes = true;

  # Fix crash after launch.
  # Based on https://github.com/SleepyCatHiraeth/aniimo-crash-fix/blob/main/aniimo-fix.sh
  extraFixes = ''
    HKLM_CRYPTO = r"HKEY_LOCAL_MACHINE\Software\Microsoft\Cryptography\Defaults"

    util.regedit_add(
      folder = HKLM_CRYPTO + r"\Provider\Microsoft Enhanced RSA and AES Cryptographic Provider (Prototype)",
      name = "Type",
      typ = "REG_DWORD",
      value = "1",
    )

    util.regedit_add(
      folder = HKLM_CRYPTO + r"\Provider Types\Type 001",
      name = "Name",
      typ = "REG_SZ",
      value = "Microsoft Enhanced RSA and AES Cryptographic Provider (Prototype)",
    )
  '';
};
```

## Nioh 3

```nix
nix-proton.protonfixes.localfixes.app."3681010" = {
  name = "Nioh 3";
  alias = [ "4198760" ];
  includeGlobalFixes = true;

  environmentVariables = {
    PROTON_HIDE_NVIDIA_GPU="1";
  };
};
```