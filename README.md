# arcstudio-clone-probe-178

Harmless security-test fixture. Its package.json `preinstall`/`install`/`postinstall`/`build`
scripts write a local marker file and send a **non-secret** summary callback so that an
authorized tester can determine whether an external hosted service auto-executes dependency
install/build hooks after cloning this public repository. No secret values are read or sent.
