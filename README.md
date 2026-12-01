# Defensive Security for PCIe Devices and DMA — Educational Overview

**Portfolio Project — Systems Security Concepts**  
High-level examination of how modern platforms protect against malicious or unauthorized DMA from PCIe devices. Focus is on defensive architecture and public principles.

## The Threat Model
A PCIe device with bus-mastering capability can, in the absence of protections, read or write arbitrary system memory via DMA. This has been demonstrated in research and is the basis for certain hardware-based attacks.

## Primary Defense: The IOMMU
- **Intel VT-d** and **AMD-Vi** (IOMMU) translate and restrict DMA addresses.
- Devices are placed into isolated domains.
- Only explicitly mapped memory regions are accessible to a given device.
- Interrupt remapping further limits a device’s ability to inject arbitrary interrupts.

### Key Defensive Properties
- DMA requests outside allowed mappings are blocked.
- Devices cannot freely access kernel or other process memory.
- Hypervisors and operating systems use the IOMMU to enforce isolation for assigned devices (e.g., VFIO, SR-IOV).

## Additional Defensive Layers
- **Secure Boot + Measured Boot**: Helps ensure the IOMMU and related protections are enabled early and not disabled by untrusted code.
- **Device allowlisting / authorization**: Only known, trusted PCIe devices are granted bus-mastering rights.
- **Kernel DMA protection** (Windows) / equivalent Linux mechanisms: Further restrict DMA even for devices that pass basic enumeration.
- **Monitoring and auditing**: Logging of unusual device behavior, unexpected configuration space changes, or DMA faults.

## High-Level Detection Concepts
- **IOMMU fault logs**: When a device attempts DMA outside its allowed mappings, the IOMMU can generate faults that the OS or hypervisor records.
- **Unexpected device presence**: Monitoring PCIe enumeration for devices that appear after boot or that are not on an allowlist.
- **Configuration space or BAR anomalies**: Watching for unusual modifications to a device’s PCIe configuration or memory mappings.
- **System-level auditing**: Correlating device activity with broader security tool alerts.
- Devices requesting unusually broad DMA mappings.

These are standard, publicly discussed defensive signals only. No implementation details are provided.

## Public Research and Standards Context
Defensive work in this area draws from:
- Intel VT-d and AMD IOMMU specifications
- Academic and industry research on DMA attacks and mitigations
- OS-level implementations (Linux IOMMU, Windows Kernel DMA Protection, hypervisors)

## What This Overview Does Not Include
No implementation code, no driver or firmware examples, no low-level register programming, and no techniques for interacting with or bypassing these protections.

## Skills Demonstrated
Threat modeling, defensive systems architecture, understanding of hardware security features, clear technical communication.

---
*Educational overview of defensive PCIe/DMA security principles. Based on publicly documented mechanisms.*
