# Rebundle_LZMA
Rebundle unity assetbundles `.bundle` files with LZMA

Requires [.Net 10](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) 

```cmd
rebundle_lzma <input_bundle> [output_bundle]
```

If no `output_bundle` is specified, the compressed file will be saved with '_LZMA' added to the input filename and it will be placed next to the input bundle.