# BIOS / UEFI notes (pending verification)

The machine is Lenovo ThinkPad T14 Gen 3 Intel, type 21AJA06YCD. Exact BIOS version and settings must be exported from the test machine; this archive does not contain a BIOS dump.

Record Secure Boot, UEFI boot policy, CPU P/E-core and SMT options, CFG Lock, virtualization/IOMMU, DVMT (if exposed), and USB-C/Thunderbolt options. Do not change firmware options blindly, especially on a working configuration. Save recovery information for any other installed OS before testing.

The internal panel was deliberately disabled early in testing, then re-enabled. The maintainer later reported correct standalone cold boot and Metal. Capture the final display configuration and BIOS screenshots for reproduction.
