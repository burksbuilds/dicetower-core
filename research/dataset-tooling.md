# Storage, labeling, and dataset tools for dice images

Research for [issue #8](https://github.com/burksbuilds/dicetower-core/issues/8), informing [issue #15](https://github.com/burksbuilds/dicetower-core/issues/15). Facts were checked against primary sources on 2026-12-30. Prices and free tiers change often. Nothing here was installed or benchmarked.

## Findings

No single open-source tool covers storage, labeling, versioning, and public sharing. Most workflows combine a file or object store, a labeling tool, and a versioning or publishing layer. Roboflow comes closest to one service, with conditions on data use and export.

Constraints from `CONSTITUTION.md` and the draft overview: original images and predictions stay unchanged and corrections are separate; the test set is locked; datasets and weights stay out of git; the upload target is swappable; there is no central project service; the workflow should fit a home server plus a GPU workstation, and also local-only storage.

### Storing images and metadata

- **Plain files.** Images beside JSON or JSON Lines metadata need no service. [DuckDB](https://duckdb.org/docs/2.0/data/json/overview) (MIT) queries JSON files directly with SQL. [SQLite](https://www.sqlite.org/copyright.html) (public domain) is an embedded alternative for an index. Hugging Face reads the same layout when metadata is in `metadata.jsonl`, `.csv`, or `.parquet` ([image datasets](https://huggingface.co/docs/hub/datasets-image)).
- **NAS shares.** TrueNAS [periodic snapshots](https://www.truenas.com/docs/scale/dataprotection/periodicsnapshottasks/addingperiodicsnapshottasks/) give cheap read-only points in time for a whole filesystem dataset. They follow a schedule and know nothing about individual rolls.
- **Self-hosted S3.** The [MinIO community repository](https://github.com/minio/minio) is archived and unmaintained. The [TrueNAS app catalog](https://github.com/truenas/apps) lists SeaweedFS, RustFS, Garage, Versity Gateway, and the MinIO fork [Silo](https://github.com/pgsty/silo) (AGPL-3.0). [SeaweedFS](https://github.com/seaweedfs/seaweedfs) and [RustFS](https://github.com/rustfs/rustfs) (both Apache-2.0) support object versioning and write-once object lock. [Garage](https://github.com/deuxfleurs-org/garage) (AGPL-3.0) [lacks versioning](https://garagehq.deuxfleurs.fr/documentation/reference-manual/s3-compatibility/). [Versity Gateway](https://github.com/versity/versitygw) (Apache-2.0) exposes an ordinary directory over S3, so the same files stay reachable both ways.
- **Hosted S3.** [Cloudflare R2](https://developers.cloudflare.com/r2/pricing/) includes 10 GB free and charges no egress. [Backblaze B2](https://www.backblaze.com/cloud-storage/pricing) includes 10 GB, then starts at $6.95/TB/month.
- The TrueNAS catalog has no CVAT, Label Studio, FiftyOne, or MLflow app. TrueNAS can run them as [custom Docker Compose apps](https://www.truenas.com/docs/scale/apps/installcustomappscreens/).

### Reviewing and labeling

- **[X-AnyLabeling](https://github.com/CVHub520/X-AnyLabeling)** is a desktop app for Windows, Linux, and macOS. It saves one JSON file per image, optionally in a [separate output directory](https://github.com/CVHub520/X-AnyLabeling/blob/main/docs/en/cli.md), and keeps a per-shape confidence score ([format](https://github.com/CVHub520/X-AnyLabeling/blob/main/docs/en/user_guide.md)). It supports [several attributes per object](https://github.com/CVHub520/X-AnyLabeling/blob/main/examples/classification/shape-level/README.md) and batch prediction with local models.
- **[Labelme](https://github.com/wkentaro/labelme)** is a simpler desktop app with [per-image JSON](https://github.com/wkentaro/labelme/blob/main/examples/tutorial/README.md) and image-level flags. Its README lists no per-object attributes. Installing with pip is free; the standalone installer is paid.
- **[CVAT](https://github.com/cvat-ai/cvat)** has a keyboard-driven [attribute mode](https://docs.cvat.ai/docs/annotation/manual-annotation/modes/attribute-annotation-mode-basics/) for stepping through many objects, [manual review](https://docs.cvat.ai/docs/qa-analytics/manual-qa/), and [consensus](https://docs.cvat.ai/docs/qa-analytics/consensus/) merging. [Contextual images](https://docs.cvat.ai/docs/annotation/manual-annotation/utilities/contextual-images/) can accompany the one image being labeled. Media is chosen when a [task is created](https://docs.cvat.ai/docs/workspace/tasks-page/) from uploads, a mounted share, or S3, and each task can carry a train or test subset. S3 on a private network may need an [allowlist entry](https://docs.cvat.ai/docs/workspace/attach-cloud-storage/). The default [Compose file](https://github.com/cvat-ai/cvat/blob/v2.87.0/docker-compose.yml) defines 18 containers, Windows needs [WSL2](https://docs.cvat.ai/docs/administration/community/basics/installation/), and the published server image is [amd64 only](https://hub.docker.com/r/cvat/server/tags).
- **[Label Studio](https://github.com/HumanSignal/label-studio)** runs from one pip package or container on SQLite or PostgreSQL ([install](https://labelstud.io/guide/install.html)). Its configurable interface supports [per-region choices](https://labelstud.io/templates/image_bbox). It [syncs new tasks](https://labelstud.io/guide/storage.html) from local or S3 storage on demand and writes annotations to separate target storage. Imported [predictions](https://labelstud.io/guide/predictions.html) stay in their own array and share IDs with the resulting annotations ([export](https://labelstud.io/guide/export.html)). In the free edition every user is an admin, and quality workflows are paid ([pricing](https://humansignal.com/pricing/)).
- **[FiftyOne](https://github.com/voxel51/fiftyone)** is a Python library and viewer backed by a bundled [MongoDB](https://docs.voxel51.com/user_guide/config.html). Samples hold custom fields and several label fields, so [evaluation](https://docs.voxel51.com/user_guide/evaluation/index.html) can compare predictions with ground truth and surface per-image errors. [Groups](https://docs.voxel51.com/user_guide/groups.html) link related images. [In-app annotation](https://docs.voxel51.com/user_guide/annotation.html) is meant for ad hoc edits and saves in place. It can also send samples to [CVAT or Label Studio](https://docs.voxel51.com/integrations/annotation.html). The open-source edition expects local or mounted media, and remote use goes through [SSH forwarding](https://docs.voxel51.com/installation/environments.html).
- **[Roboflow](https://roboflow.com/pricing)** combines labeling, [versioned snapshots](https://docs.roboflow.com/datasets/versions/dataset-versions), training, and sharing. Metadata values are flat strings, numbers, or booleans ([metadata](https://docs.roboflow.com/datasets/create-and-upload/adding-data/image-metadata)). New free projects default to public. Roboflow may use and license content from private projects unless an admin opts out, and opting out applies only going forward. The default public license limits redistribution to Roboflow Universe, though CC BY 4.0 or MIT can be chosen ([publishing](https://docs.roboflow.com/datasets/manage/make-a-project-public)). Standard exports [compress images](https://docs.roboflow.com/datasets/create-and-upload/download-a-dataset); originals need the CLI or API.

**Export formats.** YOLO detection labels hold only a class and a box ([spec](https://docs.ultralytics.com/datasets/detect/)). CVAT drops attributes in YOLO exports and puts them in a [custom COCO field](https://docs.cvat.ai/docs/dataset_management/formats/format-coco/). If a die carries type, value, and a cocked flag, the native tool format or the project's own format keeps more than a training export.

### Versioning datasets

- **[DVC](https://github.com/treeverse/dvc)** (Apache-2.0, now under lakeFS's organization) keeps small [pointer files](https://doc.dvc.org/user-guide/project-structure/dvc-files) in git and the data in a [remote](https://doc.dvc.org/user-guide/data-management/remote-storage): a local or NAS directory, SFTP, WebDAV, or S3. Data is stored under [content hashes](https://doc.dvc.org/user-guide/project-structure/internal-files), so reading it back normally goes through DVC. It has a CLI and [Python API](https://doc.dvc.org/api-reference).
- **[Oxen](https://github.com/Oxen-AI/Oxen)** (Apache-2.0) is a separate git-like system with a self-hostable server and HTTP API.
- **[lakeFS](https://github.com/treeverse/lakeFS/blob/master/LICENSE)** moved to the Business Source License, which limits free production use to unmodified, internal use.
- **[Git LFS on GitHub](https://docs.github.com/en/billing/concepts/product-billing/git-lfs)** includes 10 GiB of storage and 10 GiB of monthly bandwidth. Every download counts against the owner, and LFS stops until next month when the quota runs out without billing.
- **Hand-rolled manifests** listing file hashes per dataset version are possible with no tool, at the cost of writing and maintaining that code.

### Publishing datasets

- **Hugging Face** offers git-versioned repositories, downloads pinned to a [tag or commit](https://huggingface.co/docs/huggingface_hub/guides/download), community [pull requests](https://huggingface.co/docs/hub/repositories-pull-requests-discussions), [gated access](https://huggingface.co/docs/hub/datasets-gated), and [DOIs](https://huggingface.co/docs/hub/doi). Free public storage is best-effort, with an expectation of community value beyond the first few gigabytes. Old versions count toward usage, and the docs warn that a git repository is a poor fit for frequent writes ([limits](https://huggingface.co/docs/hub/storage-limits)). Separate [buckets](https://huggingface.co/docs/hub/storage-buckets) are mutable and unversioned.
- **Kaggle** accepts any files, recommends ZIP archives for images, and supports collaborators ([docs](https://www.kaggle.com/docs/datasets)). Versions are numbered, and owners can [delete old ones](https://github.com/Kaggle/kaggle-cli/blob/main/docs/datasets.md).
- **Zenodo**, run by CERN, issues a DOI per [version](https://help.zenodo.org/docs/deposit/manage-versions/) and retains items for the repository's lifetime. Its scope is research output, and out-of-scope content can be removed ([policies](https://about.zenodo.org/policies/)). Files can be edited for 30 days after publication ([files](https://help.zenodo.org/docs/deposit/manage-files/)).
- **GitHub Releases** attach files to tags with no stated total size or bandwidth limit ([releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)). Optional [immutable releases](https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/immutable-releases) lock assets and tags.

## Comparison

| Tool | Runs on | Cost and limits | License | Export | Automation | Lock-in |
| --- | --- | --- | --- | --- | --- | --- |
| Plain files | Local, NAS | Free | Own choice | Own format | Any language | Lowest; tooling is self-built |
| Self-hosted S3 | Home server | Free | Apache-2.0 or AGPL-3.0 | Objects as stored | S3 API | Low |
| X-AnyLabeling | Desktop | Free | GPL-3.0 | JSON, COCO, YOLO, VOC | CLI conversion, files | Low |
| Labelme | Desktop | Free via pip | GPL-3.0 | JSON; COCO, VOC by script | Files | Low |
| CVAT Community | Docker server | Free | MIT | [CVAT XML, COCO, YOLO, more](https://docs.cvat.ai/docs/dataset_management/formats/), [backups](https://docs.cvat.ai/docs/dataset_management/backup/) | [REST, Python SDK, CLI](https://docs.cvat.ai/docs/api_sdk/), webhooks | Low to moderate |
| [CVAT Online](https://www.cvat.ai/pricing/cvat-online) | Hosted | Free: 1 GB, 1 project, 3 tasks, annotations-only export. $33/month for 25 GB | Proprietary | Same formats | Same | Moderate |
| Label Studio | Desktop or server | Free; hosted from $99/month | Apache-2.0 | JSON, COCO, YOLO, VOC, CSV | [REST, Python SDK](https://labelstud.io/guide/sdk.html), [webhooks](https://labelstud.io/guide/webhooks.html) | Low to moderate |
| FiftyOne | Desktop | Free; [hosted](https://voxel51.com/pricing) free tier 20 GB | Apache-2.0 | [FiftyOne JSON, COCO, YOLO](https://docs.voxel51.com/user_guide/export_datasets.html), [Hugging Face](https://docs.voxel51.com/integrations/huggingface.html) | Python, CLI | Moderate; [versioning](https://docs.voxel51.com/enterprise/dataset_versioning.html) is paid |
| Roboflow | Hosted | 10 free credits/month; [one credit](https://roboflow.com/credits) stores 5,000 images for a month; 20 projects | Proprietary | 50+ formats incl. COCO, YOLO | REST, Python SDK, CLI | Highest |
| DVC | Local plus remote | Free | Apache-2.0 | Original files via checkout | CLI, Python | Low |
| Hugging Face | Hosted | Best-effort public, 100 GB private; [PRO $9/month](https://huggingface.co/pricing) | Chosen per repo | Original files | [CLI, Python](https://huggingface.co/docs/huggingface_hub/guides/upload), git | Low |
| Kaggle | Hosted | No charge listed; 200 GB per dataset, 200 GB private total, 50 top-level files | Chosen per dataset | Archive of files | [CLI](https://github.com/Kaggle/kaggle-cli), [kagglehub](https://github.com/Kaggle/kagglehub) | Low |
| Zenodo | Hosted | [Free](https://about.zenodo.org/terms/); 50 GB and 100 files per record, [150 GB extra](https://help.zenodo.org/docs/deposit/manage-quota/) | Required, chosen | Original files | [REST](https://developers.zenodo.org/) | Low |
| GitHub Releases | Hosted | Under 2 GiB per file, 1,000 files per release | Supplied by publisher | Original files | REST | Low |

## Experiment tracking and model registry

- **[MLflow](https://github.com/mlflow/mlflow)** (Apache-2.0) defaults to a local [SQLite file](https://mlflow.org/docs/latest/self-hosting/architecture/backend-store/) and can run as a [server](https://mlflow.org/docs/latest/ml/tracking/) with [S3 artifacts](https://mlflow.org/docs/latest/self-hosting/architecture/artifact-store/). Its [registry](https://mlflow.org/docs/latest/ml/model-registry/) has versions, lineage, and movable [aliases](https://mlflow.org/docs/latest/ml/model-registry/workflow/) such as `champion`. [Dataset tracking](https://mlflow.org/docs/latest/ml/dataset/) records a digest and source. [Authentication](https://mlflow.org/docs/latest/self-hosting/security/basic-http-auth/) is opt-in.
- **[Trackio](https://github.com/gradio-app/trackio)** (MIT) is a local-first tracker on SQLite with a `wandb`-compatible API and optional Hugging Face hosting. Its README advertises versioned artifacts and a registry.
- **[DVC experiments](https://doc.dvc.org/user-guide/experiment-management)** tie runs to git commits, and models can be versioned like data.
- **[TensorBoard](https://github.com/tensorflow/tensorboard)** (Apache-2.0) is a viewer for run metrics and graphs.
- **[Weights & Biases](https://www.coreweave.com/forge-pricing)** (hosted by CoreWeave) includes tracking and a registry free for personal use with 5 GB.
- A tagged Hugging Face model repository or an immutable GitHub release can hold published model bundles without a registry service.

## Implications for the decisions

- **Source of truth.** Keeping roll records in the project's own format, with adapters into a labeling tool, makes the tool replaceable and protects the original prediction. Letting a tool own the data saves adapter work and ties the workflow to that tool's schema.
- **Separate corrections.** Label Studio's prediction array and FiftyOne's multiple label fields match this rule most directly. Elsewhere, the adapter can import predictions into a copy and store the result as a correction.
- **Local-only minimum.** Desktop tools and FiftyOne work on plain files. A server-based workflow would need either a second supported path or a local install of the same server. Label Studio is lighter to install locally than CVAT.
- **Continuous upload.** Label Studio syncs new files into an existing project. CVAT [rejects adding data](https://github.com/cvat-ai/cvat/blob/v2.87.0/cvat/apps/engine/views.py#L1652) to an existing task, which suggests batching uploads into new tasks. Hugging Face repositories and Zenodo suit periodic publication.
- **Locked test set.** Object lock, pinned commits, and immutable releases can freeze a version. Keeping test images out of training remains the workflow's job. CVAT subsets and Hugging Face split folders only mark membership.
- **Sharing between builders.** Hugging Face pull requests and Kaggle collaborators are existing mechanisms. A home server alone has no comparable built-in path.
- **Platforms.** The automation SDKs surveyed are mostly Python. REST APIs and plain files are the language-neutral options. CVAT's published server image targets amd64 only.
- **Licenses.** Running GPL or AGPL tools alongside the MIT code differs from embedding them. Recent changes at MinIO and lakeFS show that self-hosted choices can shift.

## Remaining unknowns

- The size, format, and existing labels of the roughly 1,600 images, and the expected yearly volume.
- Whether a roll has several images that must each be labeled, and whether labels need more than boxes and classes.
- How quickly a person can correct dice in each tool. This needs a hands-on trial.
- How much public storage Hugging Face tolerates on a free account, and whether Zenodo accepts a hobby dataset.
- Whether CVAT's multi-container stack deploys cleanly as a TrueNAS custom app.
- Which license the published dataset should carry, and how to handle bystanders or rooms visible in images.
