# SimpleArray.sol
Deploy a contract on Base
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleArray {
    uint[] public numbers;

    function addNumber(uint _num) public {
        numbers.push(_num);
    }
}
