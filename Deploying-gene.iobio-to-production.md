To release gene.iobio to production, perform the following tasks. In this example, we show how to deploy version 4.9 of gene.iobio:

1. From working directory of gene.iobio on 4.9 branch, run:

   `>sh deploy.sh prod`

   - In order to run this shell script, the aws client must be installed
   - It will take a few minutes for the Cloudfront cache to be invalidated. In a few minutes, clear your browser cache and make sure https://gene.iobio.io launches. Check the version number by the gene.iobio title to make sure it is set to "4.9"

2. Add tag "gene_4.9" to GitHub repo 

3. Add release to GitHub repo (choosing "gene_4.9" tag). 
  - In the description (the release notes), enter list of all of the issues included in the release.
  - To get a list of issues, get all of the issues with the milestone "4.9". Copy all of the issues and format a list

4. Merge 4.9 into dev by creating a Pull Request comparing 4.9->dev

5. Merge 4.9 into master by creating a Pull Request comparing 4.9->master