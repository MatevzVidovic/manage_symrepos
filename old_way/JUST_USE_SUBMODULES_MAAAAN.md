

## Old scattered plan for improving symrepos before realizing I should obviously just use submodules with symbolic links.


- symrepo_test kjer na mainu pac naredis en repo ki ima /Diplomska/Framework/Work/test_sthsth.py in notraj piše "print("sthsth)
- v symrepo git repotu napisat test, ki clonea ta symrepo_test in izvede svoje operacije
- 
- rewrite this hwhole thing with python with cox. See the test if it works correctly.

- Uporablja symrepo_env.yaml file ki je na začetku prazen.
Notri je:
main_repo_run_dir_path_relative_to_wrapper_dir
symrepos:
    repo_name_id:
        path_to_repo_src_dir
        ssh_link_to_it
        branch_id
        branch_new = True


- imamo setup.sh
Ta pogleda symrepo_env.yaml
- za main repo naredi pull - če ne gre (ker imaš unsaved changes) exitamo in failamo
- za vsak symrepo specified, če ga še ni v wrapper dir-u, ga clonea v wrapper, checkouta na branch (je latest commit) (če branc_new bo v tem git repotu naredil nov git branch s tem imenom)
- naredi symrepos/ v main_repo_run_dir 
-  za vsak repo v symrepos/commit_hash.txt al kaj je :  za ta symrepo ga bo s tem commit hashom - če commit hasha ni na tem branchu moramo failat.
- glede na .symrepo_env.yml v symrepos/ naredi symlink v dir ki mora bit linked (path to repo src dir)

- imamo precommit.sh, ki dela to, kar dela zdaj

- nastavit precommit hook


- tako zdajbrez vsakega pravega dela, samo s setupom tega .symrepo_env.yml uporabnik zrihta vse, kar mora