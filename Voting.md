## Voting
> Hướng dẫn tạo ứng dụng DAPP Smart contracts Voting

### Setup ENV

* Node Package Manager (NPM)
```
$ node --version
$ npm --version
```
* Truffle Framework
```
$ npm install -g truffle
```
* Ganache
* Metamask

### Step by step
* Tạo một thư mục với tên là **voting**
* Tạo một template smart contracts từ truffle
```
$ cd voting
$ trufle unbox pet-shop
```
* Cấu trúc của một template smart contracts gồm

![](http://www.dappuniversity.com/project_directory.png)
 * **contracts directory** - Là thư mục chứa code của smart contracts
* **migrations directory** - Là thư mục chứa code để triển khải smart contracts vào blockchain
* **node_modules directory** - Là thư mục chứa tất cả các thư viện của Node
* **src directory** - Là thư mục chứa code client của ứng dụng
* **test directory** - Là thư mục chứa code test của ứng dụng
* **truffle.js** - Là file chứa config cuả smart contracts. Nó dùng để cấu hình xem smart contracts của chúng ta sẽ deploy lên blockchain nào
* Tạo một file **Votting.sol**
```
$ touch contracts/Voting.sol
```
* Following theo code sau
```
pragma solidity 0.4.2

contract Voting {
  // Read/write candidate
  string public candidate;
  contructor () {
    candidate = "Candidate 1";
  }
}
```
* Tạo file **2_deploy_contracts.js** để deploy smart contracts
```
$ touch migrations/2_deploy_contracts.js
```
* Following theo code sau trong file **migrations/2_deploy_contracts.js**
```
var Voting = artifacts.require("./Voting.sol");

module.exports = function(deployer) {
  deployer.deploy(Voting);
};
```
* Chúng ta đã thêm một hợp đồng gọi là voting và bây giờ chúng ta sẽ deploy nó lên blockchain
```
$ truffle migrate
```
* Full code của smart contracts
```
pragma solidity ^0.4.24;

contract Voting {
    // Model a Candidate
    struct Candidate {
        uint id;
        string name;
        uint voteCount;
    }
    
    // Read/write Candidates
    mapping (uint => Candidate) public candidates;

    // Store Candidates Count
    uint public candidatesCount;

    // Store account that have voted
    mapping (address => bool) public voters;

    // trigger voted event
    event votedEvent (
        uint indexed _candidateId
    );

    constructor () public {
        addCandidate("hainv");
        addCandidate("vinhnd");
        addCandidate("haitv");
    }

    function addCandidate(string _name) private{
        candidatesCount ++;
        candidates[candidatesCount] = Candidate(candidatesCount, _name, 0);
    }

    function vote(uint _candidateId) public {
        // require that they haven't voted before
        require(!voters[msg.sender]);

        // require a valid candidate
        require(_candidateId > 0 && _candidateId <= candidatesCount);

        // record a valid has voted
        voters[msg.sender] = true;

        // update candidate vote Count
        candidates[_candidateId].voteCount ++;

        // emit event
        emit votedEvent(_candidateId);
    }
}
```
* Full của file index.html
```
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="utf-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Election Results</title>

  <!-- Bootstrap -->
  <link href="css/bootstrap.min.css" rel="stylesheet">
</head>

<body>
  <div class="container" style="width: 650px;">
    <div class="row">
      <div class="col-lg-12">
        <h1 class="text-center">Election Results</h1>
        <hr />
        <br />

        <!-- Loading -->
        <div id="loader">
          <p class="text-center">Loading...</p>
        </div>
        <!-- End loading -->

        <!-- Content data -->
        <div id="content" style="display: none;">
          <table class="table">
            <thead>
              <tr>
                <th scope="col">#</th>
                <th scope="col">Name</th>
                <th scope="col">Votes</th>
              </tr>
            </thead>
            <tbody id="candidatesResults">
            </tbody>
          </table>

          <!-- Form vote candidate -->
          <form onSubmit="App.castVote(); return false;">
            <div class="form-group">
              <label for="candidatesSelect">Select Candidate</label>
              <select class="form-control" id="candidatesSelect">
              </select>
            </div>
            <button type="submit" class="btn btn-primary">Vote</button>
            <hr />
          </form>
          <!-- End form vote candidate -->

          <hr />
          <p id="accountAddress" class="text-center"></p>
        </div>
        <!-- End centent -->

      </div>
    </div>
  </div>

  <!-- jQuery (necessary for Bootstrap's JavaScript plugins) -->
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.4/jquery.min.js"></script>
  <!-- Include all compiled plugins (below), or include individual files as needed -->
  <script src="js/bootstrap.min.js"></script>
  <script src="js/web3.min.js"></script>
  <script src="js/truffle-contract.js"></script>
  <script src="js/app.js"></script>
</body>

</html>
```
* Full code của file app.js
```
App = {
  web3Provider: null,
  contracts: {},
  account: '0x0',

  init: function () {
    return App.initWeb3();
  },

  initWeb3: function () {
    if (typeof web3 !== 'undefined') {
      // If a web3 instance is already provided by Meta Mask.
      App.web3Provider = web3.currentProvider;
      web3 = new Web3(web3.currentProvider);
    } else {
      // Specify default instance if no web3 instance provided
      App.web3Provider = new Web3.providers.HttpProvider('http://localhost:7545');
      web3 = new Web3(App.web3Provider);
    }
    return App.initContract();
  },

  initContract: function () {
    $.getJSON("Voting.json", function (voting) {
      // Instantiate a new truffle contract from the artifact
      App.contracts.Voting = TruffleContract(voting);
      // Connect provider to interact with contract
      App.contracts.Voting.setProvider(App.web3Provider);

      App.listenForEvents();

      return App.render();
    });
  },

  render: function () {
    var votingInstance;
    var loader = $("#loader");
    var content = $("#content");

    loader.show();
    content.hide();

    // Load account data
    web3.eth.getCoinbase(function (err, account) {
      if (err === null) {
        App.account = account;
        $("#accountAddress").html("Your Account: " + account);
      }
    });

    // Load contract data
    App.contracts.Voting.deployed().then(function (instance) {
      votingInstance = instance;
      return votingInstance.candidatesCount();
    }).then(function (candidatesCount) {
      var candidatesResults = $("#candidatesResults");
      candidatesResults.empty();

      var candidatesSelect = $("#candidatesSelect");
      candidatesSelect.empty();

      for (var i = 1; i <= candidatesCount; i++) {
        votingInstance.candidates(i).then(function (candidate) {
          var id = candidate[0];
          var name = candidate[1];
          var voteCount = candidate[2];

          // Render candidate Result
          var candidateTemplate = "<tr><th>" + id + "</th><td>" + name + "</td><td>" + voteCount + "</td></tr>"
          candidatesResults.append(candidateTemplate);

          // Render candidate ballot option
          var candidateOption = "<option value='" + id + "' >" + name + "</ option>";
          candidatesSelect.append(candidateOption);
        });
      }
      return votingInstance.voters(App.account);
    }).then(function (hashVoted) {
      // Do not allow a user to vote
      if (hashVoted) {
        $("form").hide();
      }
      loader.hide();
      content.show();
    }).catch(function (error) {
      console.warn(error);
    });
  },

  castVote: function () {
    var candidateId = $('#candidatesSelect').val();
    App.contracts.Voting.deployed().then(function (instace) {
      return instace.vote(candidateId, {
        from: App.account
      });
    }).then(function (result) {
      $("#content").hide();
      $("#loader").show();
    }).catch(function (err) {
      console.error(err);
    });
  },

  listenForEvents: function () {
    App.contracts.Voting.deployed().then(function (instance) {
      instance.votedEvent({}, {
        fromBlock: 0,
        toBlock: 'latest'
      }).watch(function (error, event) {
        console.log("Event triggerd", event);
        App.render();
      })
    });
  }
};

$(function () {
  $(window).load(function () {
    App.init();
  });
});
```
* Build code
```
$ truffle migrate --reset
```
* Run
```
$ npm run dev
```