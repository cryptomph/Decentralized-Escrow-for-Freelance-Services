# Decentralized-Escrow-for-Freelance-Services
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.0.0/contracts/access/Ownable.sol";

contract FreelanceEscrow is Ownable {
    enum Status { Created, Funded, Completed, Disputed, Released }

    struct Agreement {
        address client;
        address freelancer;
        uint256 amount;
        Status status;
        string description;
    }

    mapping(uint256 => Agreement) public agreements;
    uint256 public agreementCount;

    event AgreementCreated(uint256 id, address client, address freelancer, uint256 amount);
    event Funded(uint256 id);
    event Completed(uint256 id);
    event Released(uint256 id, uint256 amount);

    function createAgreement(address _freelancer, string memory _desc) external payable {
        require(msg.value > 0, "Must send funds");
        agreementCount++;
        agreements[agreementCount] = Agreement({
            client: msg.sender,
            freelancer: _freelancer,
            amount: msg.value,
            status: Status.Created,
            description: _desc
        });

        emit AgreementCreated(agreementCount, msg.sender, _freelancer, msg.value);
    }

    function markCompleted(uint256 id) external {
        Agreement storage ag = agreements[id];
        require(msg.sender == ag.client, "Only client");
        ag.status = Status.Completed;
        emit Completed(id);
    }

    function releaseFunds(uint256 id) external {
        Agreement storage ag = agreements[id];
        require(msg.sender == ag.client || msg.sender == owner(), "Not authorized");
        require(ag.status == Status.Completed, "Not completed");

        ag.status = Status.Released;
        payable(ag.freelancer).transfer(ag.amount);
        emit Released(id, ag.amount);
    }
}
