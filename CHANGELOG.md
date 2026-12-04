# Changelog

## [0.3.0](https://github.com/infracost/cloudformation-aws-integration/compare/v0.2.0...v0.3.0) (2026-12-04)


### Features

* grant Bedrock catalog access to CloudFormation integration roles ([01bd81e](https://github.com/infracost/cloudformation-aws-integration/commit/01bd81e822707e988165babbba06f6dcac09de9e))
* grant Bedrock profile metadata reads - TRK-1437 ([c87e094](https://github.com/infracost/cloudformation-aws-integration/commit/c87e0949cb714d806f123b059d32d224d6959895))
* grant S3 lifecycle configuration reads ([d56648b](https://github.com/infracost/cloudformation-aws-integration/commit/d56648bbfbfbacbec5a4d5c69461c3ad19adabea))


### Bug Fixes

* allow Bedrock profile inventory (TRK-1437) ([1957664](https://github.com/infracost/cloudformation-aws-integration/commit/19576643e774197faa3125328f8123b505049526))
* drop the invalid s3:HeadObject IAM action ([c1c32a0](https://github.com/infracost/cloudformation-aws-integration/commit/c1c32a0e8265702f10de2fea5011dc40c25fba49))
* grant Bedrock catalog access to integration roles ([a850290](https://github.com/infracost/cloudformation-aws-integration/commit/a850290363c7e291a9fdc6dedaa36453425a491d))
* grant Bedrock Mantle metadata access (TRK-1437) ([f9b672c](https://github.com/infracost/cloudformation-aws-integration/commit/f9b672c566726faf59fce40e83fa5d53340d49dd))
* grant Bedrock profile metadata reads (TRK-1437) ([270e30c](https://github.com/infracost/cloudformation-aws-integration/commit/270e30c32284f693fd31acdf84516b0e8f840397))
* remove the obsolete IAM lint waiver ([c3f097e](https://github.com/infracost/cloudformation-aws-integration/commit/c3f097e2fd771f50b77ccfdf2fb5119c761da336))


### Miscellaneous

* Drop invalid HeadObject IAM action from CloudFormation ([72bfa00](https://github.com/infracost/cloudformation-aws-integration/commit/72bfa005b120aada31d11984d37788eea6b1fc99))
* pin GitHub Actions to SHAs ([#15](https://github.com/infracost/cloudformation-aws-integration/issues/15)) ([d75c4ef](https://github.com/infracost/cloudformation-aws-integration/commit/d75c4ef75141b902f2281d617e646ab15f3e6286))


### Documentation

* note the role name must start with infracost ([#20](https://github.com/infracost/cloudformation-aws-integration/issues/20)) ([7cbf12f](https://github.com/infracost/cloudformation-aws-integration/commit/7cbf12f903a6dce78f21b4042649e9e487a9d950))

## [0.2.0](https://github.com/infracost/cloudformation-aws-integration/compare/v0.1.1...v0.2.0) (2026-09-25)


### Features

* add optional infracost-bedrock role for invoking Claude models ([#14](https://github.com/infracost/cloudformation-aws-integration/issues/14)) ([af89dee](https://github.com/infracost/cloudformation-aws-integration/commit/af89deed0efc0bc37e97f13cc42978b4f47f17b7))
* **storage-lens:** add EnableAdvancedMetrics parameter ([b3259be](https://github.com/infracost/cloudformation-aws-integration/commit/b3259be423502c4b1eb7fcc8b7904a12751f65a5))
* **storage-lens:** add EnableAdvancedMetrics parameter ([b902e00](https://github.com/infracost/cloudformation-aws-integration/commit/b902e00362bbe6ba1893d62209deda4828832bf0))


### Documentation

* add Launch Stack buttons for management and member accounts ([7af5d05](https://github.com/infracost/cloudformation-aws-integration/commit/7af5d05b1cc282ecbe10425c418c97b4df60d2b5))
* add Launch Stack buttons for management and member accounts ([b024140](https://github.com/infracost/cloudformation-aws-integration/commit/b024140fd2563e74f50a8e69f28b22d9b72191a4))
* explain what each IAM permission group is for ([#13](https://github.com/infracost/cloudformation-aws-integration/issues/13)) ([7891f25](https://github.com/infracost/cloudformation-aws-integration/commit/7891f25d8b1bfa0fdb88562d138d4904d8e6bc42))

## [0.1.1](https://github.com/infracost/cloudformation-aws-integration/compare/v0.1.0...v0.1.1) (2026-08-27)


### Bug Fixes

* publish as a second job in release.yml, not a tag-triggered workflow ([a4fea04](https://github.com/infracost/cloudformation-aws-integration/commit/a4fea042e54e6c1f6edc6e2f381ce0fa0aefd5ef))
* publish in release.yml, plus release-process docs ([408d9c4](https://github.com/infracost/cloudformation-aws-integration/commit/408d9c48c5c823a6437657128212d56a21a6aa38))


### Documentation

* add org-wide StackSet deployment instructions ([c9bcc94](https://github.com/infracost/cloudformation-aws-integration/commit/c9bcc94a1059b27304d25d9b6be0f4b0838ca83f))
* add org-wide StackSet deployment instructions ([7c1d068](https://github.com/infracost/cloudformation-aws-integration/commit/7c1d0687bf97e997ae0891d0c5f92ba24b411c60))

## 0.1.0 (2026-08-25)


### Features

* wire up release-please and publish template.yaml to S3 on release ([1e2be5f](https://github.com/infracost/cloudformation-aws-integration/commit/1e2be5f6992652825ea36e0d6f6891d51037bc84))
* wire up release-please and publish template.yaml to S3 on release ([808c098](https://github.com/infracost/cloudformation-aws-integration/commit/808c09877ec24cda54a18c13fbdd1ff2882f5098))


### Bug Fixes

* correct region enforcement, anomaly monitor, and Storage Lens issues found via live testing ([3dade16](https://github.com/infracost/cloudformation-aws-integration/commit/3dade162730fc12e119fd9e500dc853b3ed87eaf))
* drop internal infra-repo reference from a public-repo comment ([06022ac](https://github.com/infracost/cloudformation-aws-integration/commit/06022ac124344b9a9c46b7fecbf16f4909519de3))
* grant s3:HeadObject alongside s3:GetObject on export buckets ([4615abc](https://github.com/infracost/cloudformation-aws-integration/commit/4615abc8716e0a7111461a7c3d6149af8b18dc38))
* grant s3:HeadObject alongside s3:GetObject on export buckets ([dc9ca8c](https://github.com/infracost/cloudformation-aws-integration/commit/dc9ca8ca3904ba81de85dba1465c43e2385968bd))
* remove Launch Stack button ([a8c3307](https://github.com/infracost/cloudformation-aws-integration/commit/a8c3307522fc0a26a947b7710f3aff341c5993cc))
* remove the broken Launch Stack button ([190f50b](https://github.com/infracost/cloudformation-aws-integration/commit/190f50bcac55108d8916f9e007cbaa8534bf1399))
* replace dead rawgit Launch Stack badge with AWS-hosted image ([b355cc2](https://github.com/infracost/cloudformation-aws-integration/commit/b355cc278c09c504984ebacb205964eb7e033790))
* use the dedicated public-templates role and fixed bucket name ([4c16204](https://github.com/infracost/cloudformation-aws-integration/commit/4c16204d536783f17590f8078923dd802ad824fb))


### Miscellaneous

* add CODEOWNERS ([9a7603b](https://github.com/infracost/cloudformation-aws-integration/commit/9a7603bb2f5fd36568c1024124df8ed97da1d296))
* set initial release version to 0.1.0 ([d91f6da](https://github.com/infracost/cloudformation-aws-integration/commit/d91f6da1bde64d7d077eb0f8bf9241de76c70115))
* set initial release version to 0.1.0 ([1103e67](https://github.com/infracost/cloudformation-aws-integration/commit/1103e670b79fc000688b34076d90ce10ec0330bc))

## Changelog

All notable changes to this project will be documented in this file. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.0.0/), auto-generated by
[release-please](https://github.com/googleapis/release-please) from conventional-commit
messages going forward.

This repo has its own release cadence, independent of
[terraform-aws-integration](https://github.com/infracost/terraform-aws-integration)'s module
version — don't compare the two version numbers directly.
