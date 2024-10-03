1. `python3 dev/set_version.py X.X.X`
2. Commit
3. Create Modules
    - https://github.com/LUCIT-Systems-and-Development/unicorn-binance-depthcache-cluster/actions/workflows/build_wheels_lucit_ubdcc_shared_modules.yml
    - https://github.com/LUCIT-Systems-and-Development/unicorn-binance-depthcache-cluster/actions/workflows/build_wheels_lucit_ubdcc_mgmt.yml
    - https://github.com/LUCIT-Systems-and-Development/unicorn-binance-depthcache-cluster/actions/workflows/build_wheels_lucit_ubdcc_restapi.yml
    - https://github.com/LUCIT-Systems-and-Development/unicorn-binance-depthcache-cluster/actions/workflows/build_wheels_lucit_ubdcc_dcn.yml
4. ./dev/release/*.sh
5. Check Docker Images in Harbor
6. Deploy to k8

