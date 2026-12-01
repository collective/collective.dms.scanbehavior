Changelog
=========


2.0.1 (unreleased)
------------------

- Nothing changed yet.


2.0.0 (2026-12-01)
------------------

- Migrated to Plone 6.2 / Python 3 (Plone 4 dropped), based on the work started by
  @laulaz on `python3`.
  [laulaz, chris-adam]
- Fixed `scan_id` indexer on Plone 6: emptying a scan id broke reindexing.
  [chris-adam]
- Added plone.meta configuration (tox, pre-commit, GitHub Actions).
  [chris-adam]
- Switched to PEP 420 native namespace packages.
  [chris-adam]
- Dropped support for Plone versions below 6.2.
  [chris-adam]


1.3.3 (2026-04-14)
------------------

- Removed scan_id column.
  [sgeulette]

1.3.2 (2025-12-16)
------------------

- Removed 'to_sign' and 'signed' fields from the behavior.
  [chris-adam]
- Fixed behavior name to `collective.dms.scanbehavior.behaviors.IScanFields`
  to avoid behavior name changed when code is refactored.
  [gbastien]

1.3.1 (2024-03-01)
------------------

- Corrected behavior zcml definition to avoid message when Plone starts.
  [sgeulette]

1.3.0 (2023-09-07)
------------------

- Improved date range.
  [sgeulette]
- Cleanup: isort, use `unittest` instead `unittest2`,
  removed dependency on `ecreall.helpers.testing`.
  [gbastien]

1.2 (2023-07-20)
----------------

- fix : [DMS-949] min & max for scan_date
  [bleybaert]

1.1 (2018-01-04)
----------------

- Added field `to_sign` to the behavior.
  [gbastien]

1.0 (2017-05-30)
----------------

- Moved version attribute to the scan tab.
  [gbastien]
- Move the signed attribute from IDmsFile schema
  [mpeeters]
- Added signed index
  [sgeulette]

0.4 (2016-04-20)
----------------

- Add version attribute.
  [sgeulette]

0.3.3 (2015-11-24)
------------------

- Don't store None in catalog. [sgeulette]

0.3.2 (2015-06-05)
------------------

- Corrected MANIFEST [sgeulette]

0.3.1 (2015-06-05)
------------------

- Modified scan_id index [sgeulette]

0.3 (2014-11-28)
----------------

- Added scan_id as index [sgeulette]

0.2.1 (2014-09-02)
------------------

- Updated changes.
- Corrected manifest.

0.2 (2014-04-15)
----------------

- renamed IScan in IScanFields.
- changed zcml description of behavior
- translate the title and description of the behavior in the interface.
- delete the folder content.
- moved the zcml definition of import step in profile.
- correct the manifest.
- renamed "scan_user" to "operator".

0.1 (2014-04-14)
----------------

- Initial release.
  [fngaha]
