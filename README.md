# Overview

Organizations are increasingly targeted by Advanced Persistent Threats (APTs), which involve complex, multi-stage tactics and diverse techniques. Cyber Threat Intelligence (CTI) sources, such as incident reports and security blogs, provide valuable insights, but are often unstructured and in natural language, making it difficult to automatically extract information. Recent studies have explored the use of AI to perform automatic extraction from CTI data, leveraging existing CTI datasets for performance evaluation and fine-tuning. However, they present challenges and limitations that impact their effectiveness. To overcome these issues, we introduce a novel dataset (CTI-HAL) manually constructed from CTI reports and structured according to the MITRE ATT&CK® framework.

If you use CTI-HAL in your research, please cite the following paper:

```bibtex
@inproceedings{cti-hal,
  title     = {{CTI-HAL: A Human-Annotated Dataset for Cyber Threat Intelligence Analysis}},
  author    = {Della Penna, Sofia and Natella, Roberto and Orbinato, Vittorio and Parracino, Lorenzo and Pianese, Luciano},
  year      = {2025},
  booktitle = {2025 IEEE European Symposium on Security and Privacy Workshops (EuroS&PW)},
  pages     = {69-78},
  publisher = {IEEE Computer Society},
  doi       = {10.1109/EuroSPW67616.2025.00014}
}
```


# Cyber Threat Intelligence Dataset

This dataset contains multiple reports related to various cyber threat groups. Below are tables summarizing the available documents.

## APT29 Reports

| Title | Document | Identifier |
|---|---|---|
| [Analysis of cyberattack on U.S. think tanks, non-profits, public sector by unidentified attackers](https://www.microsoft.com/en-us/security/blog/2018/12/03/analysis-of-cyberattack-on-u-s-think-tanks-non-profits-public-sector-by-unidentified-attackers/) | AnalysisOfCyberattackOnUS.pdf | MICROSOFT |
| [COSMICDUKE Cosmu with a twist of MiniDuke](https://blog-assets.f-secure.com/wp-content/uploads/2019/10/15163405/CosmicDuke.pdf) | CosmicDuke.pdf | COSMIC |
| [CrowdStrike’s work with the Democratic National Committee: Setting the record straight](https://www.crowdstrike.com/en-us/blog/bears-midst-intrusion-democratic-national-committee/) | CrowdStrike.pdf | CROWD |
| [THE DUKES 7 YEARS OF RUSSIAN CYBERESPIONAGE](https://blog-assets.f-secure.com/wp-content/uploads/2020/03/18122307/F-Secure_Dukes_Whitepaper.pdf) | F-Secure_Dukes_Whitepaper.pdf | DUKES |
| [“Forkmeiamfamous”: Seaduke, latest weapon in the Duke armory](https://web.archive.org/web/20181008161626/https://www.symantec.com/connect/blogs/forkmeiamfamous-seaduke-latest-weapon-duke-armory) | ForkMeIAmFamous.pdf | FORK |
| [GRIZZLY STEPPE – Russian Malicious Cyber Activity](https://www.cisa.gov/sites/default/files/publications/JAR_16-20296A_GRIZZLY%20STEPPE-2016-1229.pdf) | GrizzlySteppe.pdf | GRIZZLY |
| [Not So Cozy: An Uncomfortable Examination of a Suspected APT29 Phishing Campaign](https://cloud.google.com/blog/topics/threat-intelligence/not-so-cozy-an-uncomfortable-examination-of-a-suspected-apt29-phishing-campaign/) | NotSoCozy.pdf | COZY |
| [PowerDuke: Widespread Post-Election Spear Phishing Campaigns Targeting Think Tanks and NGOs](https://www.volexity.com/blog/2016/11/09/powerduke-post-election-spear-phishing-campaigns-targeting-think-tanks-and-ngos/) | PowerDukeWidespreadSpearPhishingCampaigns.pdf | POWER |
| [Unit 42 Technical Analysis: Seaduke](https://unit42.paloaltonetworks.com/unit-42-technical-analysis-seaduke/) | Seaduke.pdf | SEA |
| [The CozyDuke APT](https://securelist.com/the-cozyduke-apt/69731/) | TheCozyDukeAPT.pdf | COZY2 |
| [The MiniDuke Mystery: PDF 0-day Government Spy Assembler 0x29A Micro Backdoor](https://securelist.com/the-miniduke-mystery-pdf-0-day-government-spy-assembler-0x29a-micro-backdoor/31112/) | TheMiniDukeMystery.pdf | MYSTERY |
| [Dissecting One of APT29's Fileless WMI and PowerShell Backdoors (POSHSPY)](https://cloud.google.com/blog/topics/threat-intelligence/dissecting-one-ofap/) | WMIPowerShellBackdoors_POSHSPY.pdf | POSH |

## CARBANAK Reports

| Title | Document | Identifier |
|---|---|---|
| [An APT Blueprint: Gaining New Visibility into Financial Threats](https://www.bitdefender.com/files/News/CaseStudies/study/262/Bitdefender-WhitePaper-An-APT-Blueprint-Gaining-New-Visibility-into-Financial-Threats-interactive.pdf) | Bitdefender-WhitePaper-An-APT-Blueprint-Gaining-New-Visibility-into-Financial-Threats-interactive.pdf | BITDEFENDER |
| [Alleged Mastermind Behind Carbanak Crime Gang Arrested](https://threatpost.com/alleged-mastermind-behind-carbanak-crime-gang-arrested/130831/) | Alleged Mastermind Behind Carbanak Crime Gang Arrested - Threatpost.pdf | THREATPOST |
| [Arrests Put New Focus on CARBON SPIDER Adversary Group](https://www.crowdstrike.com/en-us/blog/arrests-put-new-focus-on-carbon-spider-adversary-group/) | Arrests Put New Focus on CARBON SPIDER Adversary Group.pdf | CROWD |
| [Operation Grand Mars: a comprehensive profile of Carbanak activity in 2016/17](https://www.trustwave.com/en-us/resources/blogs/spiderlabs-blog/operation-grand-mars-a-comprehensive-profile-of-carbanak-activity-in-201617/) | Operation Grand Mars a comprehensive profile of Carbanak activity in 2016-17.pdf | TRUSTWAVE1 |
| [The Great Bank Robbery: the Carbanak APT](https://securelist.com/the-great-bank-robbery-the-carbanak-apt/68732/) | The Great Bank Robbery the Carbanak APT - Securelist.pdf | KASPERSKY1 |
| [CARBANAK APT THE GREAT BANK ROBBERY](https://media.kasperskycontenthub.com/wp-content/uploads/sites/43/2018/03/08064518/Carbanak_APT_eng.pdf) | Carbanak_APT_eng.pdf | KASPERSKY2 |
| [Behind the CARBANAK Backdoor](https://cloud.google.com/blog/topics/threat-intelligence/behind-the-carbanak-backdoor/) | Behind the CARBANAK Backdoor - Mandiant.pdf | FIREEYE1 |
| [New Carbanak / Anunak Attack Methodology](https://www.trustwave.com/en-us/resources/blogs/spiderlabs-blog/new-carbanak-anunak-attack-methodology/) | New Carbanak - Anunak Attack Methodology.pdf | TRUSTWAVE2 |
| [Carbanak Continues To Evolve: Quietly Creeping into Remote Hosts](https://www.trustwave.com/en-us/resources/blogs/spiderlabs-blog/carbanak-continues-to-evolve-quietly-creeping-into-remote-hosts/) | Carbanak Continues To Evolve_ Quietly Creeping into Remote Hosts.pdf | TRUSTWAVE3 |
| [Carbanak Group uses Google for malware command-and-control](https://www.forcepoint.com/blog/x-labs/carbanak-group-uses-google-malware-command-and-control) | Carbanak Group uses Google for Malware C&C - Forcepoint.pdf | FORCEPOINT |

## FIN6 Reports

| Title | Document | Identifier |
|---|---|---|
| [FOLLOW THE MONEY: DISSECTING THE OPERATIONS OF THE CYBER CRIME GROUP FIN6](https://www.mandiant.com/sites/default/files/2021-09/rpt-fin6-1.pdf) | rpt-fin6-1.pdf | RPT1 |
| [FIN6 Cybercrime Group Expands Threat to eCommerce Merchants](https://usa.visa.com/dam/VCOM/global/support-legal/documents/fin6-cybercrime-group-expands-threat-To-ecommerce-merchants.pdf) | fin6-cybercrime-group-expands-threat-To-ecommerce-merchants.pdf | VISA |
| [FIN6 group goes from compromising PoS systems to deploying ransomware](https://social.cyware.com/news/fin6-group-goes-from-compromising-pos-systems-to-deploying-ransomware-3e9d0691) | FIN6-Cyware.pdf | CYWARE |
| [Navigating the MAZE: Tactics, Techniques and Procedures Associated With MAZE Ransomware Incidents](https://cloud.google.com/blog/topics/threat-intelligence/tactics-techniques-procedures-associated-with-maze-ransomware-incidents/) | FIN6-Maze.pdf | MAZE |
| [New Global Cyber Attack on Point of Sale Systems](https://blog.morphisec.com/new-global-attack-on-point-of-sale-systems) | FIN6-Morphisec.pdf | MORPHISEC |
| [ITG08 (aka FIN6) Partners With TrickBot Gang, Uses Anchor Framework](https://securityintelligence.com/posts/itg08-aka-fin6-partners-with-trickbot-gang-uses-anchor-framework/) | FIN6-Security_Intelligence_8.pdf | SecurityIntelligence8 |
| [More_eggs, Anyone? Threat Actor ITG08 Strikes Again](https://securityintelligence.com/posts/more_eggs-anyone-threat-actor-itg08-strikes-again/) | FIN6-SecurityIntelligence_9.pdf | SecurityIntelligence9 |
| [Pick-Six: Intercepting a FIN6 Intrusion, an Actor Recently Tied to Ryuk and LockerGoga Ransomware](https://cloud.google.com/blog/topics/threat-intelligence/pick-six-intercepting-a-fin6-intrusion/) | Pick-Six Intercepting a FIN6 Intrusion.pdf | PICK |
| [Another Victim Of The Magecart Assault Emerges: Newegg](https://malware.news/t/another-victim-of-the-magecart-assault-emerges-newegg/22888) | AnotherVictimOfTheMagecartAssaultEmerges.pdf | AnotherVictim |
| [Inside the Breach of British Airways: How 22 Lines of Code Claimed 380,000 Victims. How We Used Machine Learning to to Pinpoint the Magecart Crime Syndicate.](https://schoenbaum.medium.com/inside-the-breach-of-british-airways-how-22-lines-of-code-claimed-380-000-victims-8ce1582801a0) | InsideTheBreachOfBritishAirways.pdf | InsideTheBreach |
| [Magecart Card Skimmers Injected Into Online Shops](https://www.trendmicro.com/en_us/research/19/j/fin6-compromised-e-commerce-platform-via-magecart-to-inject-credit-card-skimmers-into-thousands-of-online-shops.html) | MagecartCardSkimmersInjectedIntoOnlineShops.pdf | MAGECART |
| [Fake Jobs: Campaigns Delivering More_eggs Backdoor via Fake Job Offers](https://www.proofpoint.com/us/threat-insight/post/fake-jobs-campaigns-delivering-moreeggs-backdoor-fake-job-offers) | MoreEggsBackdoorProofpoint.pdf | MoreEggs |

## FIN7 Reports

| Title | Document | Identifier |
|---|---|---|
| [Cyberthreats to financial institutions 2020: Overview and predictions](https://securelist.com/financial-predictions-2020/95388/) | Cyberthreats to financial institutions 2020_ Overview and predictions _ Securelist.pdf | KASPERSKY1 |
| [Mahalo FIN7: Responding to the Criminal Operators’ New Tools and Techniques](https://cloud.google.com/blog/topics/threat-intelligence/mahalo-fin7-responding-to-new-tools-and-techniques/) | Mahalo FIN7_ Responding to the Criminal Operators' New Tools and Techniques _ Mandiant _ Google Cloud Blog.pdf | FIREEYE1 |
| [Deep Insight into “FIN7” Malware Chain: From Office Macro Malware to Lightweight JS Loader](https://www.sentinelone.com/labs/deep-insight-into-fin7-malware-chain-from-office-macro-malware-to-lightweight-js-loader/) | Deep Insight into “FIN7” Malware Chain_ From Office Macro Malware to Lightweight JS Loader - SentinelLabs.pdf | SENTINELONE |
| [FIN7.5: the infamous cybercrime rig “FIN7” continues its activities](https://securelist.com/fin7-5-the-infamous-cybercrime-rig-fin7-continues-its-activities/90703/) | FIN7.5_ the infamous cybercrime rig “FIN7” continues its activities _ Securelist.pdf | KASPERSKY2 |
| [FIN7 Revisited: Inside Astra Panel and SQLRat Malware](https://flashpoint.io/blog/fin7-revisited-inside-astra-panel-and-sqlrat-malware/) | FIN7 Revisited_ Inside Astra Panel and SQLRat Malware _ Flashpoint.pdf | KASPERSKY3 |
| [Profile of an Adversary – FIN7](https://www.deepwatch.com/labs/profile-of-an-adversary-fin7/) | Profile of an Adversary - FIN7 _ Deepwatch.pdf | DEEPWATCH |
| [FIN7 Not Finished – Morphisec Spots New Campaign](https://blog.morphisec.com/fin7-not-finished-morphisec-spots-new-campaign) | FIN7 Not Finished – Morphisec Spots New Campaign.pdf | FIREEYE3 |
| [On the Hunt for FIN7: Pursuing an Enigmatic and Evasive Global Criminal Operation](https://cloud.google.com/blog/topics/threat-intelligence/fin7-pursuing-an-enigmatic-and-evasive-global-criminal-operation/) | On the Hunt for FIN7_ Pursuing an Enigmatic and Evasive Global Criminal Operation _ Mandiant _ Google Cloud Blog.pdf | FIREEYE2 |
| [HOW FIN7 ATTACKED AND STOLE DATA](https://www.justice.gov/opa/press-release/file/1084361/dl?inline=) | fact_sheet_how_fin7_attached_and_stole_data_0.pdf | DOJ |
| [Footprints of Fin7: Pushing New Techniques to Evade Detection](https://blog.gigamon.com/2017/10/08/footprints-of-fin7-pushing-new-techniques-to-evade-detection/) | Footprints of Fin7_ Pushing New Techniques to Evade Detection - Gigamon Blog.pdf | GIGAMON1 |
| [FIN7 Group Uses JavaScript and Stealer DLL Variant in New Attacks](https://blog.talosintelligence.com/fin7-stealer/#more) | FIN7 Group Uses JavaScript and Stealer DLL Variant in New Attacks.pdf | TALOS |
| [FIN7/Carbanak threat actor unleashes Bateleur JScript backdoor](https://www.proofpoint.com/us/threat-insight/post/fin7carbanak-threat-actor-unleashes-bateleur-jscript-backdoor) | FIN7_Carbanak threat actor unleashes Bateleur JScript backdoor _ Proofpoint US.pdf | PROOFPOINT |
| [Footprints of FIN7: Tracking Actor Patterns (Part 2)](https://blog.gigamon.com/2017/07/26/footprints-of-fin7-tracking-actor-patterns-part-2/) | Footprints of FIN7_ Tracking Actor Patterns (Part 2) - Gigamon Blog.pdf | GIGAMON2 |
| [Footprints of Fin7: Tracking Actor Patterns (Part 1)](https://blog.gigamon.com/2017/07/26/footprints-of-fin7-tracking-actor-patterns-part-1/) | Footprints of Fin7_ Tracking Actor Patterns (Part 1) - Gigamon Blog.pdf | GIGAMON3 |
| [Behind the CARBANAK Backdoor](https://www.fireeye.com/blog/threat-research/2017/06/behind-the-carbanak-backdoor.html) | Behind the CARBANAK Backdoor _ Mandiant _ Google Cloud Blog.pdf | FIREEYE4 |
| [FIN7 Takes Another Bite at the Restaurant Industry](https://blog.morphisec.com/fin7-attacks-restaurant-industry) | FIN7 Takes Another Bite at the Restaurant Industry.pdf | MORPHISEC |
| [To SDB, Or Not To SDB: FIN7 Leveraging Shim Databases for Persistence](https://cloud.google.com/blog/topics/threat-intelligence/fin7-shim-databases-persistence/) | To SDB, Or Not To SDB_ FIN7 Leveraging Shim Databases for Persistence _ Google Cloud Blog.pdf | FIREEYE5 |
| [FIN7 Evolution and the Phishing LNK](https://cloud.google.com/blog/topics/threat-intelligence/fin7-phishing-lnk/) | FIN7 Evolution and the Phishing LNK _ Mandiant _ Google Cloud Blog.pdf | FIREEYE6 |

## OILRIG Reports

| Title | Document | Identifier |
|---|---|---|
| [APT34: The Helix Kitten Cybercriminal Group Loves to Meow Middle Eastern and International Organizations](https://www.cyware.com/blog/apt34-the-helix-kitten-cybercriminal-group-loves-to-meow-middle-eastern-and-international-organizations-48ae) | APT34 The Helix Kitten Cybercriminal Group Loves to Meow Middle Eastern and International Organizations.pdf | CYWARE |
| [Threat Brief: Iranian-Linked Cyber Operations](https://unit42.paloaltonetworks.com/threat-brief-iranian-linked-cyber-operations/) | Threat Brief_ Iranian-Linked Cyber Operations.pdf | UNIT42_1 |
| [Please Confirm You Received Our APT](https://www.fortinet.com/blog/threat-research/please-confirm-you-received-our-apt) | Please Confirm You Received Our APT _ FortiGuard Labs .pdf | FORTINET |
| [New Targeted Attack in the Middle East by APT34, a Suspected Iranian Threat Group, Using CVE-2017-11882 Exploit](https://www.mandiant.com/resources/blog/targeted-attack-in-middle-east-by-apt34) | New Targeted Attack in the Middle East by APT34, a Suspected Iranian Threat Group, Using CVE-2017-11882 Exploit _ Google Cloud Blog.pdf | MANDIANT |
| [New Iranian Campaign Tailored to US Companies Utilizes an Updated Toolset](https://intezer.com/blog/research/new-iranian-campaign-tailored-to-us-companies-uses-updated-toolset/) | Iranian Campaign Tailored to US Companies Uses Updated Toolset - Intezer.pdf | INTEZER |
| [IRAN’S APT34 RETURNS WITH AN UPDATED ARSENAL](https://research.checkpoint.com/2021/irans-apt34-returns-with-an-updated-arsenal/) | Iran’s APT34 Returns with an Updated Arsenal - Check Point Research.pdf | RESEARCH |
| [APT34 targets Jordan Government using new Saitama backdoor](https://www.threatdown.com/blog/apt34-targets-jordan-government-using-new-saitama-backdoor/) | APT34 targets Jordan Government using new Saitama backdoor.pdf | THREATDOWN |
| [Behind the Scenes with OilRig](https://unit42.paloaltonetworks.com/behind-the-scenes-with-oilrig/) | Behind the Scenes with OilRig.pdf | UNIT42_2 |

## SANDWORM Reports

| Title | Document | Identifier |
|---|---|---|
| [Six Russian GRU Officers Charged in Connection with Worldwide Deployment of Destructive Malware and Other Disruptive Actions in Cyberspace](https://www.justice.gov/opa/pr/six-russian-gru-officers-charged-connection-worldwide-deployment-destructive-malware-and) | SixRussianGRUOfficers.pdf | SixRussianGRUOfficers |
| [Carbon Black Threat Research Technical Analysis: Petya / NotPetya Ransomware](https://blogs.vmware.com/security/2017/06/carbon-black-threat-research-technical-analysis-petya-notpetya-ransomware.html) | CarbonBlack.pdf | CarbonBlack |
| [CRASHOVERRIDE Analysis of the Threat to Electric Grid Operations](https://www.dragos.com/wp-content/uploads/CrashOverride-01.pdf) | CrashOverride.pdf | CrashOverride |
| [Mapping MITRE ATT&CK to SandWorm APT’s Global Campaign](https://www.reliaquest.com/blog/mapping-mitre-attck-to-sandworm-apts-global-campaign/) | MappingMITREToSandWormAPT.pdf | MappingMitreToSandwormAPT |
| [ExPetr/Petya/NotPetya is a Wiper, Not Ransomware](https://securelist.com/expetrpetyanotpetya-is-a-wiper-not-ransomware/78902/) | NotPetya.pdf | NotPetya |
| [Olympic Destroyer Takes Aim At Winter Olympics](https://blog.talosintelligence.com/olympic-destroyer/) | OlympicDestroyer.pdf | OlympicDestroyer |
| [Cyber-Attack Against Ukrainian Critical Infrastructure](https://www.cisa.gov/news-events/ics-alerts/ir-alert-h-16-056-01) | UkrainianCriticalInfrastructure.pdf | UkrainianCriticalInfrastructure |
| [Sandworm Team and the Ukrainian Power Authority Attacks](https://cloud.google.com/blog/topics/threat-intelligence/ukraine-and-sandworm-team/) | UkrainianPowerAuthorityAttacks.pdf | UkrainianPowerAuthorityAttacks |

## WIZARDSPIDER Reports

| Title | Document | Identifier |
|---|---|---|
| [Trickbot Adds Credential-Grabbing Capabilities](https://www.trendmicro.com/en_us/research/19/b/trickbot-adds-remote-application-credential-grabbing-capabilities-to-its-repertoire.html) | Trickbot Adds Credential-Grabbing Capabilities - Trend Micro (US).pdf | TRENDMICRO |
| [Big Game Hunting with Ryuk: Another Lucrative Targeted Ransomware](https://www.crowdstrike.com/en-us/blog/big-game-hunting-with-ryuk-another-lucrative-targeted-ransomware/) | What is Ryuk Ransomware_ The Complete Breakdown.pdf | CROWD |
| [Ryuk wakes from hibernation; FBI, DHS warn of healthcare attacks](https://www.cybersecuritydive.com/news/Ryuk-FBI-DHS-ransomware-healthcare/587961/) | Ryuk wakes from hibernation; FBI, DHS warn of healthcare attacks - Cybersecurity Dive.pdf | DIVE |

# License

The CTI-HAL annotations (technique and tactic labels, descriptions, notes, links, and dataset structure) are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE).

This license does not cover third-party material. The original CTI reports (in `reports/` and `annotated reports/`) and the excerpts quoted from them (the `context` field in `data/` and the quotations in `annotations/`) remain the property of their respective owners and are included for research purposes only.

This project makes use of MITRE ATT&CK®, which is subject to the [ATT&CK Terms of Use](https://attack.mitre.org/resources/legal-and-branding/terms-of-use/). © 2026 The MITRE Corporation. This work is reproduced and distributed with the permission of The MITRE Corporation.

# Contacts

For further information, contact us via email: sofia.dellapenna@unina.it and lorenzo.parracino@unina.it.
