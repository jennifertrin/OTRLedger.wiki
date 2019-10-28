I chose to work with bzx since it was a decentralized margin lending protocol on the Ethereum mainnet. I did not exactly have a fully functioning dapp. As a beginner with Solidity, I did not initially understand how to start integrate using Kyber and bzx. In order to help bzx generate mass adoption, I have listed suggestions to the documentation that would help better guide beginners and intermediates in Solidity. 

## **Challenge: Advanced documentation that lacked an introduction tutorial**
The Fulcrum bzx tutorial included technical terms that beginners would not learn in an intro to Solidity tutorial. In order to make the documentation more accessible, I suggest linking more technical terms to the Solidity documentation and more explanations on how to the initial steps for integration. 

For example, the Fulcrum documentation provided links to the Contract ABI on multiple test networks but did not provide an example on how to utilize the contract ABI. In order to help my understanding of Contracts ABI, I had to reference the [Contract ABI documentation](https://solidity.readthedocs.io/en/v0.5.3/abi-spec.html) on the Solidity documentation. 

I initially did not want to build on Fulcrum since I did not know how to integrate the Fulcrum smart contract into my own contract. Since connecting smart contracts is one of the most integral parts of the development process, I propose adding the following code snippet to the documentation (for Kovan):

```contract fulcrumInterface {```
<br />
    ```function borrowInterestRate() public view returns (uint256);```
<br />
    ```function avgBorrowInterestRate() public view returns (uint256);```
<br />
    ```function getBorrowAmount(uint256 escrowAmount, uint256 leverageAmount, bool withdrawOnOpen) public view returns (uint256);```
<br />
    `function mint(address receiver, uint256 depositAmount) external returns (uint256 mintAmount);`
<br />`}`
<br />
<br />
`address fulcrumkovan = 0xF1C87dD61BF8a4e21978487e2705D52AA687F97E;`
<br />
`fulcrumInterface fulcrumcontract = fulcrumInterface(fulcrumkovan);`

## **Challenge: Depreciated integrations or lack of explanations of better integrations**
Initially, I was interested in developing on the bzx.js since I was more familiar with Javascript. However, after speaking to the bzx team, I found out that more developers preferred to use Fulcrum instead of bzx.js though I was unable to understand the reason why. I propose more explanations on the most optimal platform for certain use cases/projects.

In addition, we found that the most up-to-date iToken/pToken deployments were on Kovan though Ropsten was still listed as an option. I propose listing the last updated deployments. 

