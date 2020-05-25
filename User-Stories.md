# Profile Management

1. As a user, I can run `rez.py --new` and be prompted for new profile data, which will be saved for me.
2. As a user, I can run `rez.py --existing [file]` and load up a profile from an existing file.
   * As a user, I can load all resume data from a data (json) file.
3. As a user, all entered data and loaded data will be saved into a json file and persisted automatically

# Deliverables

1. As a user, after storing my profile data, I can view templates of how I want to arrange my resume.
   * I can view these templates with dummy data
   * I can view these templates with my data in "preview" (temp file generated and open by default editor)
   * The templates will be compatible with output formats

# Examples

Create new profile:
`python3 rez.py --build-profile`

Load profile from existing file:
`python3 rez.py --load-profile`

Create Document from existing profile:
`python3 rez.py --existing [file] --template elegantResume.t --out sampleResume.docx`

The above command will take as input a specific file, parse it, extract/load the data into a Profile, then create a resume Document based off of elegantResume.t in format .docx.