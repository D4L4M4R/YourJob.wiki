docker run --name=cosmosdb \
 -p 8081:8081 -p 10250-10255:10250-10255 \
 -e AZURE_COSMOS_EMULATOR_PARTITION_COUNT=2 \
 -e AZURE_COSMOS_EMULATOR_ENABLE_DATA_PERSISTENCE=true \
 -e AZURE_COSMOS_EMULATOR_IP_ADDRESS_OVERRIDE=127.0.0.1 \
 -v ${HOME}/cosmosdb:/data \
 mcr.microsoft.com/cosmosdb/linux/azure-cosmos-emulator





docker run --name cosmosdb `
 -p 8081:8081 `
 -p 10250-10255:10250-10255 `
 -e AZURE_COSMOS_EMULATOR_PARTITION_COUNT=2 `
 -e AZURE_COSMOS_EMULATOR_ENABLE_DATA_PERSISTENCE=true `
 -e AZURE_COSMOS_EMULATOR_IP_ADDRESS_OVERRIDE=127.0.0.1 `
 -v "$HOME\cosmosdb:/data" `
 mcr.microsoft.com/cosmosdb/linux/azure-cosmos-emulator
