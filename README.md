# MFT Practice Lab

An interactive practice lab for seven stacks:

- **IBM Connect:Direct** — process language, PNODE/SNODE, COPY and SYSOPTS, RUN TASK and conditionals, the transfer queue, failure diagnosis.
- **IBM Sterling B2B Integrator** — BPML business processes, services and process data, FTP delivery, maps and EDI flows, fault handling.
- **Progress MOVEit** — Transfer sessions and folder permissions, failure codes, Automation tasks and scheduling.
- **Control-M** — job definitions in the Automation API JSON, folders and orders, scheduling criteria and calendars, conditions, locks and pools, statuses and the ctmpsm actions, On Do actions, file transfer jobs, and the 3am incident.
- **Transfer protocols** — one chapter per protocol family: SSH and SFTP, FTP and FTPS, HTTPS, AS2. What each rides on, the handshake and authentication, what the partner sees on their side, the distinctions interviewers press on, ports, FTP active and passive mode, SFTP key versus password, FTPS and HTTPS certificate and keystore trust, AS2 MDN and receipts. Exercises are the real `ssh`, `sftp`, `openssl` and `curl` command lines.
- **Configuration and troubleshooting** — configure a partner end to end, then break it: handshake failures, host key mismatch, key format and permission problems, cipher and algorithm negotiation, certificate expiry and chain, FTP passive mode and firewall, AS2 MDN not returned, and permission failures that look like transfer failures. Each failure has the real symptom, how to tell it from the look-alike, and the fix.
- **Axway MFT** — SecureTransport (edge, accounts, applications, subscriptions, routing, PGP and certificates, File Tracking) and Transfer CFT (catalog, CFTUTIL, SEND, DIAGI codes), with the naming of the rest of the Axway line.

54 chapters, 186 checked exercises. The exercises are not quizzes: you write a real Connect:Direct process or a real BPML business process and it is parsed and executed against a simulated node, you write a Control-M job definition and it is parsed the way the Automation API parses it, you work a simulated console (Connect:Direct, MOVEit, ctmpsm, CFTUTIL) or an admin panel, and the state is checked afterwards. Progress is saved in your browser; there is no account and no server.

## What is real and what is not

Statement syntax, parameters, condition codes, TCQ status codes, BPML structure, service names, folder permission behaviour, FTP reply codes, Control-M job JSON, ctmpsm parameters and states, Transfer CFT catalog states and DIAGI codes follow the vendors' documentation (IBM Connect:Direct 6.5, IBM Sterling B2B Integrator, Progress MOVEit, Control-M 9.0.x Automation API, Axway SecureTransport 5.5, Axway Transfer CFT 3.10). Vendor message identifiers are not reproduced. Screens, colours, table layouts and wording are this lab's own.

Deliberately not claimed:

- The exact `ctmpsm` STATE string for a job a user has held. The documented STATE list has no held value, so the lab prints `Held` and says so.
- Control-M Web screens, and the SecureTransport web interface and REST API. Those courses practise the documented objects and the command line, not a copy of a UI.
- Axway Gateway and Sentinel are named so you recognise them, and not practised.

## Sources

Connect:Direct and Sterling:
- Connect:Direct Process Language Reference Guide 6.5 — https://public.dhe.ibm.com/software/commerce/doc/mft/cdcommon/CDProcessesLanguageRefGuide.pdf
- Connect:Direct for UNIX User Guide — https://public.dhe.ibm.com/software/commerce/doc/mft/cdunix/41/CDU_UserGuide.pdf
- Connect:Direct status codes — https://www.ibm.com/docs/en/connect-direct/6.3.0?topic=guide-status-codes
- Sterling B2B Integrator: BPML — https://public.dhe.ibm.com/software/commerce/doc/sb2bi/v5r2/SI52_BPML_book.pdf

MOVEit:
- MOVEit Transfer folder access — https://docs.progress.com/bundle/moveit-transfer-regularuser-help/page/Folder-Access-Settings.html
- MOVEit Automation schedules — https://www.progress.com/moveit-automation/documentation/tasks/task-elements/task-schedule/how-schedules-work

Control-M:
- Automation API job properties (When, Events, If, Actions, Resources) — https://documents.bmc.com/supportu/controlm-saas/en-US/Documentation/API_CodeRef_JobProperties.htm
- Job types — https://documents.bmc.com/supportu/controlm-saas/en-US/Documentation/Job_types.htm
- File Transfer job JSON — https://documents.bmc.com/supportu/controlm-saas/en-US/Documentation/API_CodeRef_JobTypes_FileTransfer.htm
- Control-M for AFT file transfer job definition — https://documents.bmc.com/supportu/ctrlm9/help/Plugins/FILE_TRANS/Web_Help/CM_FileTransfer.htm
- Control-M Managed File Transfer — https://www.bmc.com/landing/control-m-managed-file-transfer.html
- ctmpsm utility — https://documents.bmc.com/supportu/9.0.27/en-US/Documentation/Utilities/ctmpsm.htm
- Active job statuses — https://documents.bmc.com/supportu/ctrlm9/help/Main_help/en-US/MonitoringProperties_Status.htm
- In Conditions — https://documents.bmc.com/supportu/ctrlm9/help/Main_help/en-US/2703.htm
- Do Actions parameters — https://documents.bmc.com/supportu/9.0.21/help/Main_help/en-US/93330.htm
- New Day procedure — https://documents.bmc.com/supportu/ctrlm9/help/Main_help/en-US/83057.htm
- Run Service — https://documents.bmc.com/supportu/controlm-saas/en-US/Documentation/API_Services_RunService.htm
- z/OS job JSON (Resource:Lock and Resource:Pool example) — https://documents.bmc.com/supportu/controlm-saas/en-US/Documentation/API_CodeRef_JobTypes_zOS.htm
- defjob, documented as deprecated — https://documents.bmc.com/supportu/9.0.22/en-US/Documentation/Utilities/defjob.htm
- Community: Wait Condition, condition dates and ODAT — https://thecodeforge.io/devops/control-m-wait-condition/
- Community: ctmpsm -LISTALL (BMC knowledge article) — https://bmcapps.my.site.com/casemgmt/sc_KnowledgeArticle?sfdcid=000236974
- Community: the Why screen (Stack Overflow) — https://stackoverflow.com/questions/42556655/contro-m-z-os-save-why-screen-for-each-job-waiting-execution-in-control-m

Axway:
- SecureTransport 5.5 overview — https://docs.axway.com/bundle/SecureTransport_55_AdministratorGuide_allOS_en_HTML5/page/Content/AdministratorsGuide/overview/overview.htm
- SecureTransport Edge — https://docs.axway.com/bundle/SecureTransport_55_AdministratorGuide_allOS_en_HTML5/page/Content/AdministratorsGuide/introduction/c_st_SecureTransport_Edge.htm
- Transfers (client-initiated and server-initiated) — https://docs.axway.com/r/SecureTransport_55_AdministratorGuide_allOS_en_HTML5/Content/AdministratorsGuide/transfers/transfers.htm
- Transfer sites — https://docs.axway.com/bundle/SecureTransport_55_AdministratorGuide_allOS_en_HTML5/page/Content/AdministratorsGuide/accounts/transfer-sites.htm
- Applications — https://docs.axway.com/bundle/SecureTransport_55_AdministratorGuide_allOS_en_HTML5/page/Content/AdministratorsGuide/applications/applications.htm
- Manage subscriptions — https://docs.axway.com/bundle/SecureTransport_55_AdministratorGuide_allOS_en_HTML5/page/Content/AdministratorsGuide/accounts/manage-subscriptions.htm
- Transfer statuses — https://docs.axway.com/r/SecureTransport_55_AdministratorGuide_allOS_en_HTML5/Content/AdministratorsGuide/operations/r_st_transfer_status.htm
- PGP key encryption and signing — https://docs.axway.com/bundle/SecureTransport_55_AdministratorGuide_allOS_en_HTML5/page/Content/AdministratorsGuide/setup/c_st_PGPKey.htm
- PGP transfer settings dependencies — https://docs.axway.com/bundle/SecureTransport_55_AdministratorGuide_allOS_en_HTML5/page/Content/AdministratorsGuide/setup/r_st_PGPTransferSettingsDependencies.htm
- Send To Partner routing step — https://docs.axway.com/bundle/SecureTransport_55_AdministratorGuide_allOS_en_HTML5/page/Content/AdministratorsGuide/advanced_routing/ar-steps-send-to-partner.htm
- Community: onboarding in SecureTransport, the basics — https://community.axway.com/s/article/Onboarding-in-ST-The-Basics
- Community: PGP decryption key not found for an account — https://community.axway.com/s/question/0D57S000026qos5SAA/good-old-pgp
- Transfer CFT 3.10 CFTUTIL — https://docs.axway.com/bundle/TransferCFT_310_UsersGuide_allOS_en_HTML5/page/Content/CFTUTIL/about_CFTUTIL.htm
- Transfer CFT LISTCAT — https://docs.axway.com/bundle/TransferCFT_310_UsersGuide_allOS_en_HTML5/page/Content/CFTUTIL/Monitoring/listcat.htm
- Transfer CFT SEND — https://docs.axway.com/bundle/TransferCFT_39_UsersGuide_allOS_en_HTML5/page/Content/Transfers/Subm_transfers/SEND_command_basics.htm
- Transfer CFT state parameter — https://docs.axway.com/bundle/TransferCFT_310_allOS_en_HTML5/page/state.html
- Transfer CFT DIAGI codes — https://docs.axway.com/bundle/TransferCFT_310_UsersGuide_allOS_en_HTML5/page/Content/Troubleshooting/Messages_and_Codes/diagi_diagnostic_codes.htm
- Transfer CFT control commands — https://docs.axway.com/bundle/TransferCFT_310_UsersGuide_allOS_en_HTML5/page/Content/Transfers/Trans_concepts/Transfer_control_commands.htm
- Axway MFT architecture — https://docs.axway.com/bundle/TransferCFT_310_allOS_en_HTML5/page/axway_mft_architecture.html
- Transfer CFT basic SFTP transfers — https://docs.axway.com/r/TransferCFT_310_allOS_en_HTML5/perform_basic_sftp_file_transfers
- Axway Gateway 6.17 overview (formerly XFB Gateway) — https://docs.axway.com/bundle/Gateway_6173_UsersGuide_allOS_en_HTML5/page/Content/overview/ov_gateway.htm
- Axway managed file transfer portfolio — https://www.axway.com/en/products/managed-file-transfer
- Community: Transfer CFT commands and transfer states — https://igprod.net/exploitation-of-cft

## Build

The published site is a single static HTML file (`index.html`) built with React and Vite. No backend, no runtime dependencies, progress in `localStorage`.

## Round 2 sources (protocols and troubleshooting)

Transfer protocols (SSH, FTP/FTPS, HTTPS, AS2):
- OpenSSH ssh(1) manual — https://man.openbsd.org/ssh- OpenSSH ssh-keygen(1) manual — https://man.openbsd.org/ssh-keygen- OpenSSH sftp(1) manual — https://man.openbsd.org/sftp- RFC 4253: The Secure Shell (SSH) Transport Layer Protocol — https://www.rfc-editor.org/rfc/rfc4253.txt- RFC 4252: The Secure Shell (SSH) Authentication Protocol — https://www.rfc-editor.org/rfc/rfc4252.txt- RFC 959: File Transfer Protocol — https://www.rfc-editor.org/rfc/rfc959.txt- RFC 4217: Securing FTP with TLS — https://www.rfc-editor.org/rfc/rfc4217.txt- RFC 4130: MIME-Based Secure Peer-to-Peer Business Data Interchange Using HTTP (AS2) — https://www.rfc-editor.org/rfc/rfc4130.txt- OpenSSL s_client documentation — https://docs.openssl.org/3.0/man1/openssl-s_client/- OpenSSL x509 documentation — https://docs.openssl.org/3.0/man1/openssl-x509/- curl manual page — https://curl.se/docs/manpage.htmlChapters: What a file transfer is actually made of (3 exercises); SSH and SFTP (4 exercises); FTP and FTPS (3 exercises); HTTPS (3 exercises); AS2 (2 exercises); Choosing between them (2 exercises)
Configuration and troubleshooting:
- OpenSSH ssh(1) manual (verbose levels, -i, -p, -o) — https://man.openbsd.org/ssh- OpenSSH ssh-keygen(1) manual (-R, -F, -y, -p, -l, -m, -e, -i, -Q) — https://man.openbsd.org/ssh-keygen- OpenSSH sftp(1) manual (-b, -P, -i, -v) — https://man.openbsd.org/sftp- OpenSSH ssh-keyscan(1) manual — https://man.openbsd.org/ssh-keyscan- RFC 4253: SSH Transport Layer Protocol (key exchange, host key, algorithms) — https://www.rfc-editor.org/rfc/rfc4253.txt- RFC 4252: SSH Authentication Protocol — https://www.rfc-editor.org/rfc/rfc4252.txt- RFC 959: File Transfer Protocol (reply codes, active and passive data connections) — https://www.rfc-editor.org/rfc/rfc959.txt- RFC 4217: Securing FTP with TLS (AUTH TLS, PBSZ, PROT, CCC) — https://www.rfc-editor.org/rfc/rfc4217.txt- RFC 4130: AS2 (headers, MDN, dispositions) — https://www.rfc-editor.org/rfc/rfc4130.txt- OpenSSL s_client documentation — https://docs.openssl.org/3.0/man1/openssl-s_client/- OpenSSL x509 documentation (-dates, -checkend, -subject, -issuer) — https://docs.openssl.org/3.0/man1/openssl-x509/- OpenSSL verify documentation (-CAfile, -untrusted, -purpose) — https://docs.openssl.org/3.0/man1/openssl-verify/- curl manual page (-T, --cacert, --cert, --key, --ftp-pasv, --ftp-port, -H) — https://curl.se/docs/manpage.htmlChapters: Onboarding a partner end to end (3 exercises); Handshake failures (2 exercises); Host keys and key material (2 exercises); Cipher and algorithm negotiation (2 exercises); Certificates: expiry, chain, trust (2 exercises); FTP passive mode and firewalls (2 exercises); AS2: the MDN that never comes back (2 exercises); Permissions and ownership that look like transfer failures (2 exercises); Incident: it worked yesterday (2 exercises)