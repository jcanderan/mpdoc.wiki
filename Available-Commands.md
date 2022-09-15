Here are many available commands for use in the pipeline:

Note that example is the name of a project.

## generate_fasta

**Function:** Generates the initial profile fasta for a project. This should be done for every project before it is run.

**Usage:** ./generate_fasta project_name

**Example:** ./generate_fasta example

## update_queue

**Function:** Updates the queue for project. It first checks to ensure all files that are in the "raw" folder for the project have been added to the queue. It then checks to see if all queued files have finished the profile step. If they have, it updates the NSAF values and generates the FASTA for the full-proteome search. It finally checks to see if all files have finished the full-proteome step. If they have, it updates the NSAF values for the project.

**Usage:** ./update_queue project_name

**Example:** ./update_queue example

## check_status

**Function:** This checks the status for all the files in a particular project and prints the result.

**Usage:** ./check_status project_name

**Example:** ./check_status example