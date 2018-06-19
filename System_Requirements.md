The node has the following requirements:
* At least 256MB of free memory, 128MB for the processor node. Higher depending on the max block size and caching used. Ask the processor what max block size is used.
* CPU requirements completely depend on the amount of transactions per second that are done. Ask the processor for an indication for the amount of transactions per second.
* Using the default block mining rate (once per 5 seconds): Up to 1.5GB per year the blockchain is running for storage (not counting transactions). Half the mining rate (once per 10 seconds) also means half the storage needed. Ask the processor what mining rate is used.
* For 1 transaction per second: 30GB of storage per year the blockchain is running. Half the transactions per seconds also means half the storage needed. Note that this is a very rough estimate and greatly depends on the smart contracts that are used. Ask the processor for an indication for the amount of transactions per second.
* Node.js 7.6 or higher (Tested up to version 10). The nodes should match the processor, so ask the processor what version is used.
* Postgres 9.5 or higher (Tested up to version 10). The nodes should match the processor, so ask the processor what version is used.
* A succesfully setup database according to the setup script.