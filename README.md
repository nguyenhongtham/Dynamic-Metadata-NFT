# Dynamic-Metadata-NFT
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract DynamicBaseNFT is ERC721, Ownable {
    uint256 public nextTokenId;
    mapping(uint256 => uint256) public levels;

    constructor() ERC721("DynamicBase", "DBNFT") {}

    function mint() external {
        uint256 tokenId = nextTokenId++;
        _safeMint(msg.sender, tokenId);
        levels[tokenId] = 1;
    }

    function levelUp(uint256 tokenId) external {
        require(ownerOf(tokenId) == msg.sender, "Not owner");
        levels[tokenId]++;
    }

    function tokenURI(uint256 tokenId) public view override returns (string memory) {
        return string(abi.encodePacked("https://api.base.example/nft/", levels[tokenId]));
    }
}

