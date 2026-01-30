# AWS Cloud-Shield: Network Architecture & Traffic Flow

## 🗺️ Visual Topology
This diagram illustrates the logical isolation of the environment within the AWS Dublin (eu-west-1) region.

```mermaid
graph TD
    Internet((Internet)) <--> IGW[Internet Gateway]
    subgraph AWS_Cloud [AWS Region: eu-west-1]
        subgraph VPC [VPC: 10.0.0.0/16]
            IGW <--> RT[Route Table]
            subgraph Public_Subnet [Public Subnet: 10.0.1.0/24]
                RT <--> SG{Security Group}
                SG <--> EC2[EC2 Instance: Ubuntu 22.04]
            end
        end
    end
