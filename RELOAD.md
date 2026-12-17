# Photo Mode reload adapter

The upstream checkout at 3f011bcea6115f11130871f8ca3b60f0d5661edf contains only a README. The ReleasePatch project is included here. Use the original PhotoMode.dll from the audited release, and keep the result separate from the installed mod.

Run this folder's Build-Reload.ps1 with -GameDir, -OriginalDll and -OutputDll. It requires PowerShell 7 and the .NET 10 SDK. The output file must be new. Live testing is pending. Test two disable and enable cycles and verify there are no duplicate controls or callbacks.
