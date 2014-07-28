# OSGJS main build



First, clone a copy of the main git repo by running:

    git clone git://github.com/cedricpinson/osgjs.git
    cd osgjs
    npm install # before you may need to npm install -g grunt-cli
    grunt build


The built version of osgjs will be put in the `build/` subdirectory.


# OSGJS website build
    git clone git://github.com/cedricpinson/osgjs.git
    cd osgjs
    npm install # before you may need to npm install -g grunt-cli
    grunt website
It builds osgjs, then clone the whole osgjs into builds/web as 'gh-page' branch, it copies theres the osgjs built, the documentation,  builds the website using wintersmith; and then add/commit/push the "gh-pages" to the osgjs repository 