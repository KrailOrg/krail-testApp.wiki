
# Change Log for krail-testapp


# [0.10.5.0](https://github.com/davidsowerby/krail-testapp/tree/develop) (2017-09-11)

## Summary

- Updated kaytee-plugin to 0.18.8.0
- Fix [26](https://github.com/davidsowerby/krail-testApp/issues/26) Update plugin, JSON export using Gson instead of Jackson
- Fix [25](https://github.com/davidsowerby/krail-testApp/issues/25) Update to kaytee-plugin 0.18.5.0 VersionCheck task now works
- Re-instated kaytee-plugin
- Updated kotlin
- Disabled kaytee-plugin, see [71](https://github.com/davidsowerby/kaytee-plugin/issues/71)
- Merge branch 'vaadin7' into develop
- Krail to 0.10.2.0, krail-jpa to 0.10.1.0, Gradle to 4.1, krail-bench to 0.10.1.0
- Krail to 0.10.2.0, krail-jpa to 0.10.1.0, Gradle to 4.1
- Krail to 0.10.0.0
- Fix [580](https://github.com/davidsowerby/krail/issues/580) Vaadin plugin updated, Gradle wrapper updated
- Krail 0.9.10.27
- Krail 0.9.10.26
- Krail 0.9.10.25
- Fixed LoginTest by not using NavigationTree (see #21).  Final item to Fix [20](https://github.com/davidsowerby/krail-testApp/issues/20)
- See [20](https://github.com/davidsowerby/krail-testApp/issues/20) NotifyTest fixed by not attempting to close notifications
- Fix [11](https://github.com/davidsowerby/krail-testApp/issues/11) Previously ignored test - added delay
- Updated version
- Fixed MultiUserOptions test, see [20](https://github.com/davidsowerby/krail-testApp/issues/20)
- Updated to Krail 0.9.10.24.  Error in test corrected
- Updated to Krail 0.9.10.23
- KayTee applied.  Tests require local instance of Tomcat to be up and running. Push to Bintray disabled
- Tests run with locally installed Tomcat, and sutiable delay before actually starting the test
- Gradle wrapper updated
- gitignore corrected
- Release notes
- Version info
- Fix [10](https://github.com/davidsowerby/krail-testApp/issues/10) Push failure
- Fix [9](https://github.com/davidsowerby/krail-testApp/issues/9) Separated from master project


## Issues closed

### Fixes
- [10](https://github.com/davidsowerby/krail-testApp/issues/10) Push fails on Tomcat 8
- [20](https://github.com/davidsowerby/krail-testApp/issues/20) KayTee build: Unit Test failed
- [25](https://github.com/davidsowerby/krail-testApp/issues/25) kaytee versioncheck fails
- [26](https://github.com/davidsowerby/krail-testApp/issues/26) Export config task fails
 

### Quality
- [10](https://github.com/davidsowerby/krail-testApp/issues/10) Push fails on Tomcat 8
- [11](https://github.com/davidsowerby/krail-testApp/issues/11) Occasional failure of NavigationTest.navigateToInvalidPage
 

### Tasks
- [9](https://github.com/davidsowerby/krail-testApp/issues/9) Separate from master project
- [580](https://github.com/davidsowerby/krail/issues/580) gradle-vaadin-plugin 1.1 
 


## Detail

Updated kaytee-plugin to 0.18.8.0


---

Fix [26](https://github.com/davidsowerby/krail-testApp/issues/26) Update plugin, JSON export using Gson instead of Jackson


---

Fix [25](https://github.com/davidsowerby/krail-testApp/issues/25) Update to kaytee-plugin 0.18.5.0 VersionCheck task now works


---

Re-instated kaytee-plugin


---

Updated kotlin


---

Disabled kaytee-plugin, see [71](https://github.com/davidsowerby/kaytee-plugin/issues/71)


---

Merge branch 'vaadin7' into develop

# Conflicts:
#	build.gradle


---

Krail to 0.10.2.0, krail-jpa to 0.10.1.0, Gradle to 4.1, krail-bench to 0.10.1.0


---

Krail to 0.10.2.0, krail-jpa to 0.10.1.0, Gradle to 4.1


---

Krail to 0.10.0.0


---

Fix [580](https://github.com/davidsowerby/krail/issues/580) Vaadin plugin updated, Gradle wrapper updated


---

Krail 0.9.10.27


---

Krail 0.9.10.26


---

Krail 0.9.10.25


---

Fixed LoginTest by not using NavigationTree (see #21).  Final item to Fix [20](https://github.com/davidsowerby/krail-testApp/issues/20)


---

See [20](https://github.com/davidsowerby/krail-testApp/issues/20) NotifyTest fixed by not attempting to close notifications


---

Fix [11](https://github.com/davidsowerby/krail-testApp/issues/11) Previously ignored test - added delay

Failure in NavTreePageObject stops other test from working, see [21](https://github.com/davidsowerby/krail-testApp/issues/21).  Test ignored until post Vaadin 8


---

Updated version


---

Fixed MultiUserOptions test, see [20](https://github.com/davidsowerby/krail-testApp/issues/20)


---

Updated to Krail 0.9.10.24.  Error in test corrected


---

Updated to Krail 0.9.10.23


---

KayTee applied.  Tests require local instance of Tomcat to be up and running. Push to Bintray disabled


---

Tests run with locally installed Tomcat, and sutiable delay before actually starting the test


---

Gradle wrapper updated


---

gitignore corrected


---

Release notes


---

Version info


---

Fix [10](https://github.com/davidsowerby/krail-testApp/issues/10) Push failure

The renaming of the war file has been removed from build.gradle, including it caused errors.  File is now renamed as part of Dockerfile.
Subsequently realised that war renaming is fine, just needs IDEA to use the exploded war, or to set up build paths for exploded/standard war correctly in IDEA

UITestServlet removed, it was causing an Atmosphere warnings about duplicate Endpoints

@Ignore two intermittent test failures, see [11](https://github.com/davidsowerby/krail-testApp/issues/11) and [15](https://github.com/davidsowerby/krail-testApp/issues/15)


---

Fix [9](https://github.com/davidsowerby/krail-testApp/issues/9) Separated from master project

Also upgraded Vaadin TestBench to 4.0.3, as tests were failing
Vaadin Push seems to have stopped working - see [527](https://github.com/davidsowerby/krail/issues/527)


---
---

# [0.8.2](https://github.com/davidsowerby/krail-testapp/tree/0.8.2) (2016-02-13)

## Summary

- Released at version 0.8.2
- Release notes and version.properties generated
- Version files updated
- See [520](https://github.com/davidsowerby/krail/issues/520) Some View name keys set
- See [517](https://github.com/davidsowerby/krail/issues/517) Vaadin 7.6.2
- [36](https://github.com/davidsowerby/krail-master/issues/36) rename build file
- Option.set() parameter order changed
- See [343](https://github.com/davidsowerby/krail/issues/343) Multiuser testing
- Refactoring changes in core, see [460](https://github.com/davidsowerby/krail/issues/460)
- Fix #508 restructured packages
- SQLInjection cleared by rewrtiign Daos
- [340](https://github.com/davidsowerby/krail/issues/340) FindBugs analysis complete
- Fix [246](https://github.com/davidsowerby/krail/issues/246) Annotation sitemap entry in TestApp
- [496](https://github.com/davidsowerby/krail/issues/496) Vaadin 7.6.1
- Tests for [89](https://github.com/davidsowerby/krail/issues/89)
- Shiro cache enabled
- Vaadin 7.6.0


## Issues closed

### Tasks
- [246](https://github.com/davidsowerby/krail/issues/246) Test app to include file and annotation sitemap entries
 


## Detail

Released at version 0.8.2

---

Release notes and version.properties generated


---

Version files updated


---

See [520](https://github.com/davidsowerby/krail/issues/520) Some View name keys set


---

See [517](https://github.com/davidsowerby/krail/issues/517) Vaadin 7.6.2


---

[36](https://github.com/davidsowerby/krail-master/issues/36) rename build file

reverted to 'build.gradle' to enable Travis


---

Option.set() parameter order changed

See [511](https://github.com/davidsowerby/krail/issues/511)


---

See [343](https://github.com/davidsowerby/krail/issues/343) Multiuser testing

Tests added


---

Refactoring changes in core, see [460](https://github.com/davidsowerby/krail/issues/460)


---

Fix #508 restructured packages


---

SQLInjection cleared by rewrtiign Daos


---

[340](https://github.com/davidsowerby/krail/issues/340) FindBugs analysis complete


---

Fix [246](https://github.com/davidsowerby/krail/issues/246) Annotation sitemap entry in TestApp

File based Sitemap definition has been removed from Krail since the issue was raised
 The test app already contains an annotated entry - specific test step added


---

[496](https://github.com/davidsowerby/krail/issues/496) Vaadin 7.6.1

And Guava 19.0


---

Tests for [89](https://github.com/davidsowerby/krail/issues/89)


---

Shiro cache enabled


---

Vaadin 7.6.0


---
---

# [0.8.1](https://github.com/davidsowerby/krail-testapp/tree/0.8.1) (2015-12-30)

## Summary

- Released at version 0.8.1
- Release notes and version.properties generated
- Updated version and version description
- Tests amended for [486](https://github.com/davidsowerby/krail/issues/486)
- Fix #485 Use event bus providers
- [482](https://github.com/davidsowerby/krail/issues/482) Vaadin 7.5.10
- Vaadin 7.5.9
- See [477](https://github.com/davidsowerby/krail/issues/477) Vaadin 7.5.8
- See [474](https://github.com/davidsowerby/krail/issues/474) Vaadin 7.5.7
- Fix [8](https://github.com/davidsowerby/krail-testApp/issues/8) Intermittent test failure LocaleTest


## Issues closed

### Quality
- [8](https://github.com/davidsowerby/krail-testApp/issues/8) Intermittent test failure, LocaleTest
 


## Detail

Released at version 0.8.1

---

Release notes and version.properties generated

---

Updated version and version description


---

Tests amended for [486](https://github.com/davidsowerby/krail/issues/486)


---

Fix #485 Use event bus providers

Replaced all cases of @UIBus, @SessionBus and @GlobalBus annotated constructor parameters with UOIBusProvider, SessionBusProvider and GlobalBusProvider


---

[482](https://github.com/davidsowerby/krail/issues/482) Vaadin 7.5.10


---

Vaadin 7.5.9


---

See [477](https://github.com/davidsowerby/krail/issues/477) Vaadin 7.5.8


---

See [474](https://github.com/davidsowerby/krail/issues/474) Vaadin 7.5.7

Upgrade to Vaadin 7.5.7


---

Fix [8](https://github.com/davidsowerby/krail-testApp/issues/8) Intermittent test failure LocaleTest

Changes to tests:
- Adjusted timeout for navigating to URL (probably made no difference to this problem)
- Allowed additional time in LocaleTest before switching Locale (test was failing intermittently)


---
---

# [0.8.0](https://github.com/davidsowerby/krail-testapp/tree/0.8.0) (2015-08-09)

## Summary

- Released at version 0.8.0
- Release notes and version.properties generated
- Pre-release - update version descriptions and version properties
- Vaadin 7.5.3
- Fix #449 Vaadin 7.5.2
- JPaView made scrollable
- DefaultPatternSourceProvider added and tested
- See [432](https://github.com/davidsowerby/krail/issues/432) Support for Export Keys
- [439](https://github.com/davidsowerby/krail/issues/439) Vaadin 7.5.1
- refactoring krail-jpa
- SubPagePanelPageObject revised
- Separated OptionContainer from Pattern
- OptionView shows active and selected options sources
- JpaView modified for revised JpaContainerProvider
- Flexible DAO selection (davidsowerby/krail#434 and davidsowerby/krail#435)
- [433](https://github.com/davidsowerby/krail/issues/433) Vaadin 7.5.0
- Trivial parameter name change
- Persistence and JPA  improvements
- Fix [6](https://github.com/davidsowerby/krail-testApp/issues/6) Test for @Transactional missing
- [429](https://github.com/davidsowerby/krail/issues/429)  Fluent methods in I18NModule


## Issues closed

### Quality
- [6](https://github.com/davidsowerby/krail-testApp/issues/6) No test for JPA @Transactional
 

### Tasks
- [6](https://github.com/davidsowerby/krail-testApp/issues/6) No test for JPA @Transactional
 


## Detail

Released at version 0.8.0

---

Release notes and version.properties generated

---

Pre-release - update version descriptions and version properties


---

Vaadin 7.5.3

see [455](https://github.com/davidsowerby/krail/issues/455)


---

Fix #449 Vaadin 7.5.2


---

JPaView made scrollable


---

DefaultPatternSourceProvider added and tested


---

See [432](https://github.com/davidsowerby/krail/issues/432) Support for Export Keys

DerbyDatabaseWriter added


---

[439](https://github.com/davidsowerby/krail/issues/439) Vaadin 7.5.1


---

refactoring krail-jpa


---

SubPagePanelPageObject revised

The previous method for returning the visible sub-pages fails.  Cause is not certian, but could be the change of theme - the old method relied on the getText() method of the panel.

 Revised to actually look for the navigation buttons


---

Separated OptionContainer from Pattern

Data now loads correctly but issue with Jpa method of storing entity (davidsowerby/krail-jpa#12)


---

OptionView shows active and selected options sources

Renaming to DefaultOptionSource
OptionKey is no longer immutable, but there is a setter only for the default value.  This is useful for setting a common default for groups of options (see ```SourcePanel``` for an example)


---

JpaView modified for revised JpaContainerProvider


---

Flexible DAO selection (davidsowerby/krail#434 and davidsowerby/krail#435)

Tests updated
Option selection uses OptionJpaDao in the functional tests


---

[433](https://github.com/davidsowerby/krail/issues/433) Vaadin 7.5.0


---

Trivial parameter name change


---

Persistence and JPA  improvements

Some small changes in Krail core to make Dao structure simpler
Major changes in krail-jpa to provide a single, simplified, transaction-managed generic Dao (```BaseJpaDao```).  krail-jpa also has a simplified API for instance configuration.  This includes removing BlockDao and StatementDao which were not very useful in practice.
Generic Dao can be instantiated for any persistence unit, using annotation identification.
The test-app  adds tests for Dao providers to ensure that bindings are operating correctly


---

Fix [6](https://github.com/davidsowerby/krail-testApp/issues/6) Test for @Transactional missing

Additional step to test persistence through @Transactional added


---

[429](https://github.com/davidsowerby/krail/issues/429)  Fluent methods in I18NModule

All relevant methods now fluent, so this module could now be fully configured without sub-classing.
Also made naming more consistent - the terms 'source' and 'reader' had been mixed up
Some breaking changes because of the renaming


---
---

# [0.7.10](https://github.com/davidsowerby/krail-testapp/tree/0.7.10) (2015-06-14)

## Summary

- Released at version 0.7.10
- Release notes and version.properties generated
- Removed unnecessary closeNotification() - which has also strangely lost its ability to close
- Updated version information
- Merge branch 'develop' of https://github.com/davidsowerby/krail-testApp into develop
- Tests for [423](https://github.com/davidsowerby/krail/issues/423)
- See [411](https://github.com/davidsowerby/krail/issues/411) Login status panel shows correct state
- Tests for [423](https://github.com/davidsowerby/krail/issues/423)
- Fix #411 Login status panel shows correct state
- Vaadin 7.4.8
- Replaces DefaultRealm with TestAppRealm and TrivialCredentialsStore, TrivialUserAccount for more flexible access control testing
- Upgrade to Vaadin 7.4.7


## Issues closed
   None

## Detail

Released at version 0.7.10

---

Release notes and version.properties generated

---

Removed unnecessary closeNotification() - which has also strangely lost its ability to close


---

Updated version information


---

Merge branch 'develop' of https://github.com/davidsowerby/krail-testApp into develop


---

Tests for [423](https://github.com/davidsowerby/krail/issues/423)


---

See [411](https://github.com/davidsowerby/krail/issues/411) Login status panel shows correct state


---

Tests for [423](https://github.com/davidsowerby/krail/issues/423)


---

Fix #411 Login status panel shows correct state


---

Vaadin 7.4.8


---

Replaces DefaultRealm with TestAppRealm and TrivialCredentialsStore, TrivialUserAccount for more flexible access control testing
Tests for new Shiro annotation MethodInterceptors.  Removed paus() statements, as change to krail-bench removes the need for most of them


---

Upgrade to Vaadin 7.4.7


---
---

# [0.7.9](https://github.com/davidsowerby/krail-testapp/tree/0.7.9) (2015-06-02)

## Summary

- Released at version 0.7.9
- Release notes and version.properties generated
- Version info updated
- Tests for OptionPopup
- Restore to default added to OptionPopup.  This deletes the user level option entry, thus defaulting to next highest ranked entry.
- OptionKey includes default value, OptionPopup introduced
- nullkey removed from default of 18NKey, so some values required
- See [402](https://github.com/davidsowerby/krail/issues/402) UI changed for revised user notifications
- Fluent init calls for DefaultUIModule
- Tests modified for [292](https://github.com/davidsowerby/krail/issues/292)
- Grid3x3ViewBase added
- [396](https://github.com/davidsowerby/krail/issues/396) Private pages visibility


## Issues closed
   None

## Detail

Released at version 0.7.9

---

Release notes and version.properties generated

---

Version info updated


---

Tests for OptionPopup


---

Restore to default added to OptionPopup.  This deletes the user level option entry, thus defaulting to next highest ranked entry.


---

OptionKey includes default value, OptionPopup introduced


---

nullkey removed from default of 18NKey, so some values required


---

See [402](https://github.com/davidsowerby/krail/issues/402) UI changed for revised user notifications


---

Fluent init calls for DefaultUIModule

See [374](https://github.com/davidsowerby/krail/issues/374).  Remove the end for sub-classing DefaultUIModule just to set the UI class and application name.  Both can now be done in the Binding Manager by:

 - new DefaultUIModule().applicationTitleKey(key).uiClass(clazz)


---

Tests modified for [292](https://github.com/davidsowerby/krail/issues/292)


---

Grid3x3ViewBase added

A convenience KrailView class with a 3x3 grid


---

[396](https://github.com/davidsowerby/krail/issues/396) Private pages visibility

The issue with BasicForest was causing private pages not to display properly.  Test added to confirm that this is no longer the case


---
---

# [0.7.8](https://github.com/davidsowerby/krail-testapp/tree/0.7.8) (2015-05-19)

## Summary

- Released at version 0.7.8
- Release notes and version.properties generated
- Updated version info
- Vaadin 7.4.6
- Vaadin 7.4.5
- Drilldown removed from @Caption etc, as it is no longer used by the I18NProcessor
- Modified views as a result of [283](https://github.com/davidsowerby/krail/issues/283)
- Updated to reflect simplification of application setup, see [374](https://github.com/davidsowerby/krail/issues/374)
- UI modified to include Option
- [371](https://github.com/davidsowerby/krail/issues/371) ViewBase implements KrailView.beforeBuild()
- See [374](https://github.com/davidsowerby/krail/issues/374) UIModule provides defaults
- Update README.md


## Issues closed
   None

## Detail

Released at version 0.7.8

---

Release notes and version.properties generated

---

Updated version info


---

Vaadin 7.4.6


---

Vaadin 7.4.5


---

Drilldown removed from @Caption etc, as it is no longer used by the I18NProcessor


---

Modified views as a result of [283](https://github.com/davidsowerby/krail/issues/283)


---

Updated to reflect simplification of application setup, see [374](https://github.com/davidsowerby/krail/issues/374)


---

UI modified to include Option


---

[371](https://github.com/davidsowerby/krail/issues/371) ViewBase implements KrailView.beforeBuild()

Empty implementations removed


---

See [374](https://github.com/davidsowerby/krail/issues/374) UIModule provides defaults

UIModule was previously abstract and had to be sub-classed for every application.  It has been renamed DefaultUIModule, and uses DefaultApplicationUI to remove the need for sub-classing.  This application updated for this change.


---

Update README.md

---
---

# [0.7.7](https://github.com/davidsowerby/krail-testapp/tree/0.7.7) (2015-04-20)

## Summary

- Released, see tag for version
- Generated Release Notes
- Updated version information
- Upgrade to Vaadin 7.4.4
- Upgrade to Vaadin 7.4.3
- Tests modified to support changes to DAOs in [5](https://github.com/davidsowerby/krail-jpa/issues/5)
- Merge branch 'krail317' into develop
- Modify tests to support changes to krail-bench
- Testapp Tests pass on host tomcat 7


## Issues closed
   None

## Detail

Released, see tag for version

---

Generated Release Notes


---

Updated version information


---

Upgrade to Vaadin 7.4.4


---

Upgrade to Vaadin 7.4.3


---

Tests modified to support changes to DAOs in [5](https://github.com/davidsowerby/krail-jpa/issues/5)


---

Merge branch 'krail317' into develop


---

Modify tests to support changes to krail-bench

Standardised use of multiple drivers, and correct handling of trailing slash, see [317](https://github.com/davidsowerby/krail/issues/317)


---

Testapp Tests pass on host tomcat 7


---
---

# [0.7.6](https://github.com/davidsowerby/krail-testapp/tree/0.7.6) (2015-03-21)

## Summary

- Released, see tag for version
- Release Notes updates
- Release notes and version.properties generated
- Version update information
- Change to test for [257](https://github.com/davidsowerby/krail/issues/257)
- [353](https://github.com/davidsowerby/krail/issues/353) Vaadin 7.4.2
- [260](https://github.com/davidsowerby/krail/issues/260) Tests set up for Tomcat 8
- Changes to support [18](https://github.com/davidsowerby/krail-master/issues/18)
- Modify test timing for container


## Issues closed
   None

## Detail

Released, see tag for version

---

Release Notes updates


---

Release notes and version.properties generated

---

Version update information


---

Change to test for [257](https://github.com/davidsowerby/krail/issues/257)


---

[353](https://github.com/davidsowerby/krail/issues/353) Vaadin 7.4.2

Updated tests.  Had to undo the fix of #152, as it was causing mock to fail for VaadinSession.  Raised a new ticket #354.
rechecked and eliminated some 'force' statements in the Gradle ResolutionStrategy


---

[260](https://github.com/davidsowerby/krail/issues/260) Tests set up for Tomcat 8

Now defaults to Tomcat 8


---

Changes to support [18](https://github.com/davidsowerby/krail-master/issues/18)


---

Modify test timing for container

The push test in a container needed to be slowed down


---
---

# [0.7.5](https://github.com/davidsowerby/krail-testapp/tree/0.7.5) (2015-03-14)

## Summary

- Released, see tag for version
- Release notes and version.properties generated
- Updated version information
- See [346](https://github.com/davidsowerby/krail/issues/346) ViewChangeListeners replaced by Event Bus
- Widgetset deleted and aded to .gitignore
- See [349](https://github.com/davidsowerby/krail/issues/349) Event bus does not need to be injected into subscribers, only publishers.
- See [345](https://github.com/davidsowerby/krail/issues/345) Locale change listeners replaced by event bus
- [342](https://github.com/davidsowerby/krail/issues/342) Scopes corrected
- See [304](https://github.com/davidsowerby/krail/issues/304) Change to logback


## Issues closed
   None

## Detail

Released, see tag for version

---

Release notes and version.properties generated

---

Updated version information


---

See [346](https://github.com/davidsowerby/krail/issues/346) ViewChangeListeners replaced by Event Bus


---

Widgetset deleted and aded to .gitignore


---

See [349](https://github.com/davidsowerby/krail/issues/349) Event bus does not need to be injected into subscribers, only publishers.


---

See [345](https://github.com/davidsowerby/krail/issues/345) Locale change listeners replaced by event bus


---

[342](https://github.com/davidsowerby/krail/issues/342) Scopes corrected

Some new tests, but also the need to explicilty add standard pages has been removed.


---

See [304](https://github.com/davidsowerby/krail/issues/304) Change to logback

Logging configuration files changed


---
---
