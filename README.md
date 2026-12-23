# AWS NAT Gateway Lab

A guided AWS Academy lab from my cloud computing coursework at Northwest Vista College. The exercise explored internet connectivity for a private subnet using a NAT gateway.

## What I practiced

- Compared connectivity checks from the public and private instances as labeled in my lab notes.
- Reviewed successful ICMP replies from ping tests.
- Learned how a public NAT gateway can provide outbound internet access for private-subnet instances when routing and security rules allow it.

## Lab evidence

### Public instance connectivity check

![Redacted ping responses from the public-instance test](public-connectivity.png)

### Private instance connectivity check

![Redacted ping responses from the private-instance test](private-connectivity.png)

The screenshots show ping replies. The instance roles come from my lab notes. The saved screenshots do not independently show the NAT gateway or route-table configuration.

## Troubleshooting approach

If a private instance cannot reach the internet, I would check the private subnet's route to the NAT gateway, the NAT gateway's state and public subnet route to an internet gateway, and the relevant security group and network ACL rules. I would then retest and document the result.

## What I learned

This exercise helped me understand how subnet placement and routing affect outbound connectivity. I also practiced checking connectivity results while protecting account and network identifiers.

All screenshots are cropped and redacted. This was a guided educational lab.

## Reference

[Amazon VPC NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
