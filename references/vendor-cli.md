# Official vendor command references

Use these links to locate the relevant manual. Links for specific models or releases are examples. Cite them directly only when the documentation covers the target device and release. Otherwise, search the vendor's site using the product family, software release, manual title, and command or feature. Open the document and verify its title and scope. Do not guess a URL by replacing its version number.

## Cisco

- Browse [Catalyst 9300 Command References](https://www.cisco.com/c/en/us/support/switches/catalyst-9300-series-switches/products-command-reference-list.html) by device family or [IOS XE 17 Command References](https://www.cisco.com/c/en/us/support/ios-nx-os-software/ios-xe-17/products-command-reference-list.html) by software release. For other families, search `site:cisco.com` for the appropriate Command Reference.
- Distinguish IOS, IOS XE, IOS XR, and NX-OS. Review Command Modes, Command History, and Usage Guidelines to confirm support for the target interface type and release.
- **Firewalls** - Identify the running software (ASA or FTD) and the active manager before choosing instructions. Hardware model alone is insufficient.
- **ASA** - Use [Cisco Secure Firewall ASA Command References](https://www.cisco.com/c/en/us/support/security/adaptive-security-appliance-asa-software/products-command-reference-list.html) for the installed release. Check command mode, security context, and applicability to routed or transparent mode.
- **FTD** - Use the [Threat Defense CLI reference](https://www.cisco.com/c/en/us/td/docs/security/firepower/command_ref/b_Command_Reference_for_Firepower_Threat_Defense/using_the_FTD_CLI.html) for supported setup and troubleshooting operations. Do not translate ASA policy commands into FTD CLI steps. For policy changes, verify the manager and device releases and use the applicable management guide. If the manager is unknown, request that detail before specifying the workflow.
- **FMC and FDM** - For Firewall Management Center, check the deployment preview, policy differences, and selected devices in the [FMC deployment guide (7.6 example)](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/760/management-center-device-config-76/get-started-deployment.html). For local Firewall Device Manager, review pending changes and deployment scope in [FDM Getting Started (7.6 example)](https://www.cisco.com/c/en/us/td/docs/security/firepower/760/fdm/fptd-fdm-config-guide-760/fptd-fdm-get-started.html). Verify the rollback method for the same manager and release.

## Juniper Networks

- Filter [CLI Explorer](https://apps.juniper.net/cli-explorer/reference) by product and release. You can also search `site:juniper.net/documentation` or `site:networkingdocs.hpe.com` for the Junos CLI Reference, such as the [interface-mode configuration statement](https://www.juniper.net/documentation/us/en/software/junos/cli-reference/topics/ref/statement/interface-mode-edit-interfaces.html).
- Distinguish Junos OS from Junos OS Evolved. For configuration statements, check Hierarchy Level and Release Information. For operational commands, consult the corresponding Operational Commands section. For switching, confirm whether the device uses Enhanced Layer 2 Software (ELS) syntax.

## Aruba (HPE Aruba Networking)

- Search `site:arubanetworking.hpe.com/techdocs` by switch series and software release. For AOS-CX, consult the Command-line Interface Reference Guide, such as the [6300/6400 interface commands chapter](https://arubanetworking.hpe.com/techdocs/AOS-CX/10.17.1000/HTML/CLI_6300-6400/GUID-A9333129-139C-40C7-8175-BB85FC1B5929.html). For AOS-S, use the guides for the specific model, such as the [2930M/F software documentation](https://arubanetworking.hpe.com/techdocs/AOS-S/DocPortal/Content/ArubaTopics/Switches/2930MF.htm).
- Identify the operating system first, then check command context, supported platforms, and release history. When the term "trunk" appears, clarify whether the goal is VLAN tagging or link aggregation.

## Palo Alto Networks

- Select the Configure or Ops section for the target release in the [PAN-OS 11.1+ CLI Command Hierarchy](https://docs.paloaltonetworks.com/ngfw/pan-os-cli-quick-start/cli-command-hierarchy), such as the [PAN-OS 11.2 Configure CLI Command Hierarchy](https://docs.paloaltonetworks.com/ngfw/pan-os-cli-quick-start/cli-command-hierarchy/pan-os-11-2-configure-cli-command-hierarchy). For other releases, search `site:docs.paloaltonetworks.com` for the corresponding CLI Quick Start.
- Determine whether configuration takes place on the firewall or through Panorama. Confirm the target virtual system, device group, or template. Use the command hierarchy to verify paths and parameters. Check commit and push scope separately for the target release to avoid committing unrelated candidate changes.

## Fortinet

- Search `site:docs.fortinet.com` by product and full version number for the [FortiOS CLI Reference](https://docs.fortinet.com/document/fortigate/latest/cli-reference/84566/fortios-cli-reference) or [FortiSwitchOS CLI Reference](https://docs.fortinet.com/document/fortiswitch/8.0.0/fortiswitchos-cli-reference/608648/introduction). Confirm the release after opening the document. Official PDF examples include [FortiOS 7.4.0](https://fortinetweb.s3.amazonaws.com/docs.fortinet.com/v2/attachments/9193cdf6-ef51-11ed-8e6d-fa163e15d75b/FortiOS-7.4.0-CLI_Reference.pdf) and [FortiSwitchOS 7.4.2](https://fortinetweb.s3.amazonaws.com/docs.fortinet.com/v2/attachments/f74ae2f4-8e10-11ee-a142-fa163e15d75b/FortiSwitchOS-7.4.2_CLI_Reference.pdf).
- Distinguish FortiGate, standalone FortiSwitch, and FortiGate-managed FortiSwitch deployments. Choose the manual for the system where the configuration is applied. Verify global or VDOM scope, table entry identifiers, nested configuration levels, and how list updates behave.

## Huawei

- Select the product and release in [Info-Finder](https://info.support.huawei.com/info-finder/vue/zh/enterprise/index) and open the command lookup tool, as shown for [eKitEngine S220](https://info.support.huawei.com/info-finder/search-center/zh/enterprise/switch/-pid-261208099/commands) and [AR2000](https://info.support.huawei.com/info-finder/search-center/zh/enterprise/routers/ar2000-pid-250823414/commands). Alternatively, search `site:support.huawei.com/enterprise` or `site:info.support.huawei.com` for the model, release, and "Command Reference".
- Check the product's VRP version, command syntax, view, defaults, and usage guidelines. Confirm how changes take effect and how to save them. Verify the scope of each undo command.
- Treat Info-Finder as a lookup aid. Confirm support in the official product documentation for the target model and release before marking a command verified.

## H3C

- Select the product family and model in the [H3C Documentation Center](https://www.h3c.com/cn/Service/Document_Software/Document_Center/). Under Reference Guides, find the Command Reference for the target release, such as the [S5000V6-EI / S5135S-SI Layer 2 LAN Switching Command Reference](https://www.h3c.com/cn/Service/Document_Software/Document_Center/Switches/Catalog/S5000P/S5000V6-EI/Command/Command_Manual/H3C_S5000V6_EI_S5135S_SI_CR_R3507Pxx-23951/03/). You can also search `site:h3c.com/cn/Service/Document_Software`.
- Confirm the supported models and Comware release in the manual, then open the relevant feature volume. Check the view, user roles, parameters, defaults, and usage guidelines. Verify H3C syntax and behavior independently even when another platform uses the same command name.

## MikroTik

- Confirm whether the device is running RouterOS or SwOS. The model alone cannot identify the management method on dual-boot switches.
- **RouterOS** - Follow the console menu path in the [CLI Reference](https://manual.mikrotik.com/docs/cli-reference/) for the installed release to verify commands, properties, and argument types. Use [CLI Reference Version Comparison](https://manual.mikrotik.com/docs/cli-reference/compare-versions/) to check differences between listed releases. For v6 and v7 differences, consult the [v7 migration guide](https://manual.mikrotik.com/docs/getting-started/upgrading-to-v7/), paying particular attention to BGP, OSPF, and routing filters. If a matching manual is unavailable, do not assume newer syntax applies.
- **SwOS** - Open the relevant product series in the [official SwOS manual](https://manual.mikrotik.com/docs/bridging-and-switching/swos/). SwOS supports web management only. Describe configuration, verification, and rollback by page, field, and target value. Do not generate RouterOS commands.
