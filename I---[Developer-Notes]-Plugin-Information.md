General working will be provided under this page for various aspects of design for the PearlZip Application.

## I - Plugin Compatibility Scenarios (Redundant: Improved upon with feature ticket PZ-256)

Some general test cases have been thought up in order to help determine typical plugin replacement scenarios when installing over an older version. This has helped determine cases where failure modes can occur that trigger the safe mode functionality of PearlZip and also to flesh out typical safe use cases by considering 'classpath hell' type degenerate scenarios that result from installations. 

It is noted that in safe mode a purge/purge all plugin(s) functionality can help baseline the PearlZip environment to ensure a clean install of a new plugin. In addition, the metadata file for plugins can stipulate explicitly what plugins need to be removed (via key _remove-pattern_) in certain scenarios.

The scenarios and failure modes are tabulated below:

Scenario | Setup | Expectations | Purpose
-- | -- | -- | --
Current: Lib A: Old format <br/> Install: Lib A: New format <br/> Action: Install New Version | Providers dir: Lib A-1.0.0 <br/> Manifest dir: - | Providers dir: Lib A-2.0.0 <br/> Manifest dir: Lib A.MF <br/><br/> SAFE <br/> Purge old plugin and install new by file pattern matching | Install a new version of library where the old version is of a legacy format with no persisted manifest
Current: Lib A: New format <br/> Install: Lib A: New format <br/> Action: Install New Version | Providers dir: Lib A-1.0.0 <br/> Manifest dir: Lib A.MF | Providers dir: Lib A-2.0.0 <br/> Manifest dir: Lib A.MF <br/><br/> SAFE <br/> Replace old plugin with new and update manifest | Install a new version of library where the old version is of the latest format with persisted manifest
Current: Lib A: New format <br/> Install: Lib A: New format <br/> Action: Install Same Version | Providers dir: Lib A-1.0.0 <br/> Manifest dir: Lib A.MF | Providers dir: Lib A-1.0.0 <br/> Manifest dir: Lib A.MF <br/><br/> SAFE <br/> Replaces library and reinstalls | Reinstall library where the plugin uses the new format (with persisted manifests)
Current: Lib B: Old Format <br/> Install: Lib A: New format <br/> Action: Install Lib A <br/> Note:  Common dependency lineage Lib C-X.X.X (Lib A, Lib B) - Not same version | Providers dir: Lib B Lib C-1.0.0 <br/>  Manifest dir: - | Providers dir: <br/> Lib B <br/> Lib C-2.0.0 Lib A <br/> Manifest dir: Lib B.MF <br/><br/> BREAKING CASE - BACKWARD COMPATIBILITY <br/> Old format plugin requirements ignored. Lib B is partial | Install new library where there is a different old format library installed with common dependencies. The old library does not enforce preservation of dependency and get purged.
Current:Lib B: New Format <br/> Install:Lib A: New Format <br/> Action: install Lib A <br/> Note:  Common dependency lineage Lib C-X.X.X (Lib A, Lib B) - Not same version | Providers dir: Lib B Lib C-1.0.0 <br/> Manifest dir: Lib B.MF | Providers dir: Lib B <br/> Lib C-2.0.0 Lib C-1.0.0 Lib A <br/> Manifest dir: <br/> Lib B.MF <br/> Lib A.MF <br/><br/> POTENTIAL BREAKING CASE <br/> Multiple version of dependency C could break plugins. | Install new library where there is a different new format library with common dependency, but not the same version. Two versions of the common dependency lineage is kept.
Current: - <br/> Install:Lib A: Old Format <br/> Action: install Lib A | Providers dir: - <br/> Manifest dir: - | Providers dir: - <br/> Manifest dir: - <br/><br/> SAFE <br/> Old format no longer gets installed. | Installing old version plugin is blocked.
Current:Lib B: New Format <br/> Install:Lib A: New Format <br/> Action: install Lib A <br/> Note: no common dependency | Providers dir: Lib B <br/> Manifest dir: Lib B.MF | Providers dir: <br/> Lib B <br/> Lib A <br/> Manifest dir: <br/> Lib B.MF <br/> Lib A.MF <br/><br/> SAFE No common dependencies. Straight add of new library. | Install new library where current library installed is different and has no common dependency. Both plugins are independent and installed.
Current: Lib B: New Format <br/> Lib A: Old Format <br/> Install: Lib A: New Format <br/> Action: install New Version <br/> Note:  Common dependency lineage Lib C-X.X.X (Lib A, Lib B) - Same version | Providers dir: <br/> Lib A-1.0.0 <br/> Lib C-1.0.0 <br/> Lib B <br/> Manifest dir: Lib  B.MF | Providers dir: <br/> Lib A-2.0.0 <br/> Lib C-1.0.0 <br/> Lib B <br/>  Manifest dir: <br/> Lib  B.MF <br/> Lib  A.MF <br/><br/> SAFE <br/> No issue as plugin is upgraded. No dependency conflicts. | Common dependency with same version between different plugins will be preserved due to requirement of newly installed plugin. The old plugin is replaced
Current: Lib B: New Format <br/> Lib A: Old Format <br/> Install: Lib A: New Format <br/> Action: install New Version <br/> Note:  Common dependency lineage Lib C-X.X.X (Lib A, Lib B) - Different version | Providers dir: <br/> Lib A <br/> Lib C-1.0.0 <br/> Lib B <br/> Manifest dir: <br/> Lib <br/> B.MF | Providers dir: <br/> Lib A <br/> Lib C-1.0.0 <br/> Lib C-2.0.0 <br/> Lib B <br/> Manifest dir: <br/> Lib <br/> B.MF Lib <br/> A.MF <br/><br/> POTENTIAL BREAKING CASE <br/> Multiple version of dependency C could break plugins. | Other new format plugin forces multiple version of dependencies.
Current: Lib B: New Format <br/> Lib A: Old Format <br/> Install: Lib A: New Format <br/> Action: install New Version <br/> Note: No common dependency | Providers dir: <br/> Lib A-1.0.0 <br/> Lib C-1.0.0 <br/> Lib B <br/> Manifest dir: <br/> Lib <br/> B.MF | Providers dir: <br/> Lib A-2.0.0 <br/> Lib C-2.0.0 <br/> Lib B <br/> Manifest dir: <br/> Lib <br/> B.MF <br/> Lib A.MF <br/><br/> SAFE <br/> Old library does not prevent deletion of old dependencies and libs due to common name/identifier. B independent of A. | Old format library is replace by newer new format library.
Current: Lib B: New Format <br/> Lib A: New Format <br/> Install: Lib A: New Format <br/> Action: install New Version <br/> Note: No common dependency | Providers dir: <br/> Lib A-1.0.0 <br/> Lib C-1.0.0 <br/> Lib B <br/> Manifest dir: <br/> Lib B.MF <br/> Lib A.MF | Providers dir: <br/> Lib A-2.0.0 <br/> Lib C-2.0.0 <br/> Lib B <br/> Manifest dir: <br/> Lib B.MF <br/> Lib A.MF <br/><br/> SAFE <br/> New plugin overwrites old plugin. No dependencies preserved from old plugin. B independent of A. | New plugin replaces old plugin and dependencies in lineage.

The scenario elaborates on the current state of the plugins installed and what is to be installed. When it specifies an old version plugin, it is one which does not have the MF file and is not deployed via the pzax format. Hence, when it comes to purging legacy plugins no metadata is available to ascertain dependencies and so no guarantees can be made about their functionality. The action specifies the process that is to be taken with the new plugin and notes are provided for specifics of the use case such as common dependencies (which can have an impact on functionality guarantees aforementioned).

Setup specifies the state of the ~/.pz/providers and ~/.pz/manifests directories in initial state. Expectations outlines what the state of these folders would be after the install process completes. Notes are given as to whether the case is degenerate in terms of functionality due to missing dependencies etc.

Finally, the purpose column gives a high level reason for the use case and what it represents. 

## II - Updated Plugin Compatibility Scenarios (PZ-256)
As part of ticket PZ-256, changes have been made to ensure that each plugin is loaded within its own ModuleLayer. Hence, providing isolation of dependencies with sister plugins installed for use with the PearlZip application. All plugins will take the application ModuleLayer as its parent and so will have access to  the platform modules bundled with PearlZip when creating a reduced JVM. These platform modules will be listed below. If any other platform modules are required, this would require a custom build of PearlZip with explicit dependencies added.

PearlZip does not utilise OSGi to handle the load/unload of Modules. A custom lightweight java modules system has been used to manage the plugins. Further information about how to setup plugins using the appropriate manifest file will be provided below. The plugin jar itself will not require any custom files (the manifest is located in the pzax deployment package outside of jar) and will utilise standard java mechanisms and should ideally be written java 9+ with modular java in mind. Details regarding packaging will also be provided below too (Which allows automatic plugin ingestion by the PearlZip application).

#### Bundled java platform modules 
PearlZip is bundled with the following java platform modules: 
- java.base
- java.datatransfer
- java.instrument
- java.management
- java.net.http
- java.rmi
- java.security.jgss
- java.sql
- java.xml
- jdk.crypto.ec
- jdk.unsupported
- java.compiler
- java.desktop
- java.logging
- java.naming
- java.prefs
- java.scripting
- java.security.sasl
- java.transaction.xa
- jdk.crypto.cryptoki
- jdk.jsobject
- jdk.xml.dom

This can be easily identified by running jdeps on the source e.g.: `jdeps -module-path <path locations> -m <root module name>`

#### Library dependencies (As of 0.0.5.0)
- pearl-zip-archive-acc-X.X.X.X
- commons-compress-1.21
- xz-1.8
- pearl-zip-archive-szjb-X.X.X.X
- pearl-zip-license-X.X.X.X
- javafx-base-17.0.1
- javafx-base-17.0.1-mac
- javafx-graphics-17.0.1
- javafx-graphics-17.0.1-mac
- javafx-controls-17.0.1
- javafx-controls-17.0.1-mac
- javafx-fxml-17.0.1
- javafx-fxml-17.0.1-mac
- javafx-web-17.0.1
- javafx-web-17.0.1-mac
- javafx-media-17.0.1
- javafx-media-17.0.1-mac
- nsmenufx-3.0.2
- jfa-1.1.8
- jna-5.6.0
- eventbus-3.2.0
- jackson-dataformat-xml-2.13.3
- jackson-core-2.13.3
- jackson-annotations-2.13.3
- jackson-databind-2.13.3
- stax2-api-4.2.1
- woodstox-core-6.2.7
- jakarta.xml.bind-api-4.0.0
- jakarta.activation-api-2.1.0
- pearl-zip-archive-X.X.X.X
- pearl-zip-lang-pack-en-GB-X.X.X.X
- sevenzipjbinding-16.02-2.01
- postgresql-42.4.1
- checker-qual-3.5.0
- jfoenix-9.0.10
- junit-jupiter-engine-5.5.2
- apiguardian-api-1.1.0
- junit-platform-engine-1.5.2
- opentest4j-1.2.0
- junit-platform-commons-1.5.2
- junit-jupiter-api-5.5.2
- junit-platform-runner-1.5.2
- junit-4.12
- junit-platform-launcher-1.5.2
- junit-platform-suite-api-1.5.2
- mockito-core-3.9.0
- byte-buddy-1.10.20
- byte-buddy-agent-1.10.20
- objenesis-3.2
- mockito-junit-jupiter-3.9.0
- openjfx-monocle-jdk-12.0.1+2
- testfx-core-4.0.16-alpha
- hamcrest-core-1.3
- assertj-core-3.13.2
- testfx-junit5-4.0.16-alpha
- log4j-core-2.17.1
- log4j-api-2.17.1

#### PZAX deployment package
PZAX (PearlZip Archive Extension) file is a single unit which can be consumed by PearlZip in order to automatically install the plugin for use on restart. By format it is effectively a repurposed zip archive used specifically by PearlZip for extension installation purposes. The MF file is validated and contains control information for the deployment process. The file itself is a properties file and is delimited by ':'. Some key properties are noted below:

|Property|Description|Example Value|
|-------|------------|-------------|
|name|Plugin name. Ideally should not contain spaces so should use hyphens instead [mandatory]|name:plugin-xyz|
|min-version|The minimum version of PearlZip the plugin supports [optional]|min-version:0.0.2.0|
|max-version|The maximum version of PearlZip the plugin supports [optional]|max-version:0.0.5.0|
|license|The location of a text file containing license information [multiple entries supported][optional]|license:license.txt|
|theme|Specifies theme name to be copied over from pzax file. It will be a directory below the root directory in the pzax archive [multiple entries supported][optional]||
|lib-file|Specifies a jar archive to be copied to Module Layer directory. Can specify hashing algorithm to check for integrity [multiple entries supported][mandatory]|lib-file:SHA256:a-dependency.jar<br/><br/>lib-file:N/A:another-dependency.jar|

##### References
- An example MF file can be found [here](https://github.com/aashutos/zip4j-pearl-zip-plugin/blob/master/scripts/MF)</li>
- An example packaging script can be found [here](https://github.com/aashutos/zip4j-pearl-zip-plugin/blob/master/scripts/create-deploy-package.sh)