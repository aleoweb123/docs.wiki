# New Features

## Connect Wallet

- Download [Soter | Aleo Wallet](aleo123.com)
- Click on  "Connect Wallet", the wallet pops out, and then enter your password.
  ![Alt text](./img/connect-wallet.png)
  ![Alt text](./img/connect-wallet-2.png)
- “Copy Address” and “Disconnect” are available for your options.

## Program Details

- **Program Owner** who deploys the Program is newly added.
- Tab **Source Code** is newly added.
  - Aleo code, get the code from `https://vm.aleo.org/api/testnet3/program/{programID}`; key words are highlighted for easy reading. 
    ![Alt text](./img/aleocode.png)
  - Leo code, source code uploaded by "Program Owner" is shown as below (It is the Program Owner who ensures the correctness of the code).
    ![Alt text](./img/leocode.png)
    - Uploading Requirements: The code MUST be uploaded by Program Owner. During the process, Program Owner will sign the message once and no fee incurred.
    <center class="half">
        <img src="./img/sign-message.png" width="50%"/>
    </center>

    - When the wallet address connected is the same with that of Program Owner, the editing function is enabled.
- Tab **Execute** is newly added.
  - `Function Name` All functions against current Program are displayed here.
  - `Input #X` All input boxes are displayed in line with the number of input parameters of the selected Function.
  - User correctly enters input parameters (Parameter validity verification not finished yet).
    <center class="half">
        <img src="./img/execute.png" width="75%"/><img src="./img/confirm.png" width="25%"/>
    </center>

  - Click on “Confirm”, start executing and waiting before it is completed.
    <center class="half">
        <img src="./img/createtransaction.png" width="50%"/><img src="./img/createtransaction2.png" width="50%"/>
    </center>

- Tab **Read Mappings** is newly added.
  - `Mapping Name` Here it displays all mappings,`key type` and `value type` against current Program, select one mapping.
  - `Mapping Key` Enter correct key and then click **Read**, view the query results.
    ![Alt text](./img/readmapping.png)