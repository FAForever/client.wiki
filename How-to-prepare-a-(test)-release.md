1. Merge stuff into a test branch (e.g. `develop-test`), have everyone rebase their PR branches so they can be ff-merged
1. Check that people have tested their PRs and then the tip of the test branch 
1. Find testing slaves to test MSI
1. Merge test branch into develop (should be ff!) (PRs and issues should auto-close now)
1. Make a branch (release/0.XX.YY-preZ) and a tag (release/0.XX.YY-preZ)
1. Don't forget to push the tag
1. Distribute release to testers