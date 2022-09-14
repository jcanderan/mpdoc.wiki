# Queue Configuration
![website_admin_queues](https://user-images.githubusercontent.com/23535425/190215804-a1f39c86-3af4-4834-859a-0938852e35bb.png)

This page allows one to view all the files added to the queue system, their associated project, the filename, sample, status, error status, whether the file has been set to be skipped, and the associated job.

### Description of Columns
**ID:** Internal ID for the filename.

**Project:** The associated project.

**Filename:** The filename for the queue entry (directories stripped).

**Sample:** The associated sample in the case of fractions. Set fractions to be the same sample.

**Status:** The current step for the queue entry.

**Error:** The error status for the queue entry. This will either be "No Error", "Retry", or "Failed". Files with the "Failed" file status have a problem that needs to be resolved.

**Skip:** Whether the file was set to be skipped and therefore not include in queue processing or analysis.

**Job:** The associated job in the case of HPC situations. Files can be set to different job IDs to allow spread out processing using queue software (e.g. slurm). For example, one can set some files to job 0 and some to job 1 and submit a batch for job 0 to slurm and submit a batch for job 1 to slurm.
