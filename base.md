// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract BaseStateMachine {
    address public owner;

    enum State {
        INIT,
        BUILD,
        TEST,
        DEPLOYED,
        ACTIVE,
        PAUSED,
        FINISHED
    }

    State public currentState;

    struct Transition {
        State from;
        State to;
        uint256 timestamp;
        string note;
    }

    uint256 public transitionCount;
    mapping(uint256 => Transition) public transitions;

    event StateChanged(State from, State to, string note);

    modifier onlyOwner() {
        require(msg.sender == owner, "Not owner");
        _;
    }

    constructor() {
        owner = msg.sender;
        currentState = State.INIT;
    }

    function advanceState(State newState, string calldata note) external onlyOwner {
        require(uint256(newState) > uint256(currentState), "Invalid transition");

        transitions[transitionCount] = Transition(
            currentState,
            newState,
            block.timestamp,
            note
        );

        emit StateChanged(currentState, newState, note);

        currentState = newState;
        transitionCount++;
    }

    function forcePause(string calldata note) external onlyOwner {
        transitions[transitionCount] = Transition(
            currentState,
            State.PAUSED,
            block.timestamp,
            note
        );

        emit StateChanged(currentState, State.PAUSED, note);

        currentState = State.PAUSED;
        transitionCount++;
    }

    function deposit() external payable {}

    function withdraw() external onlyOwner {
        payable(owner).transfer(address(this).balance);
    }

    function changeOwner(address newOwner) external onlyOwner {
        owner = newOwner;
    }
}
