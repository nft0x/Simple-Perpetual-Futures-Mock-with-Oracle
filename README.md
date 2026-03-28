# Simple-Perpetual-Futures-Mock-with-Oracle
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/access/Ownable.sol";
import "@chainlink/contracts/src/v0.8/interfaces/AggregatorV3Interface.sol";

contract SimplePerp is Ownable {
    AggregatorV3Interface public priceFeed;
    mapping(address => int256) public positions; // long positive, short negative

    constructor(address _priceFeed, address initialOwner) Ownable(initialOwner) {
        priceFeed = AggregatorV3Interface(_priceFeed);
    }

    function openPosition(int256 size) external {
        (, int256 price,,,) = priceFeed.latestRoundData();
        positions[msg.sender] += size * int256(price) / 1e8;
    }

    function closePosition() external {
        positions[msg.sender] = 0;
        // Settlement logic with PnL here
    }
}
