1. Download DynMOTD.tar.gz (you can use wget)
2. Extract package and assign executable permission

    `tar -xzf DynMOTD.tar.gz`

    `cd DynMOTD`

    `sudo chmod +x dynmotd`

3. Install DynMOTD, create config file and reconfigure it

    `sudo ./dynmotd --install`

    `dynmotd --createconfig`

    `dynmotd --config`

4. Restart sshd service

    `sudo service sshd restart`

5. Now you can use DynMOTD

    `dynmotd`