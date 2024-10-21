1. `python3 dev/set_version.py X.X.X`
2. `./dev/sphinx/create_docs.sh`
3. Commit
4. Create Modules
    - https://github.com/LUCIT-Systems-and-Development/unicorn-binance-depthcache-cluster/actions/workflows/build_wheels_lucit_ubdcc_shared_modules.yml
    - https://github.com/LUCIT-Systems-and-Development/unicorn-binance-depthcache-cluster/actions/workflows/build_wheels_lucit_ubdcc_mgmt.yml
    - https://github.com/LUCIT-Systems-and-Development/unicorn-binance-depthcache-cluster/actions/workflows/build_wheels_lucit_ubdcc_restapi.yml
    - https://github.com/LUCIT-Systems-and-Development/unicorn-binance-depthcache-cluster/actions/workflows/build_wheels_lucit_ubdcc_dcn.yml
    - https://github.com/LUCIT-Systems-and-Development/unicorn-binance-depth-cache-cluster/actions/workflows/gh_release.yml
5. `./dev/docker/release.sh`
6. Check Docker Images in Harbor
7. set Version in `dev/helm/lucit-ubdcc/Chart.yaml`
8. `./dev/helm/release.sh`
