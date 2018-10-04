Welcome to the programming wiki!

10/4/18
Using Pipenv:
   Replaces Pip, virtualenv and requirements.txt
   No need to update security patches in sub-dependencies
   Keeps all dependencies and subdependencies deterministic
   No need for a virtualenvironment to store packages
   Packages could share the same sub packages with diff versions such as package_a needs version>=1.0 and 
      package_b needs version<2.0, no need to specify sub-dependency ranges

$ pipenv --python 3.6
$ pipenv install <package> --dev (for development only)
Ready to deploy
   $ pipenv lock (lock file enables deterministic builds), do not edit Pipfile.lock directly
  then $ pipenv install --ignore-pipfile (locks in everything when pipenv lock was issued)

To develop a project
   $ pipenv install --dev
Pipfile
   Doensn't specify any subdependencies
