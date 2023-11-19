## Welcome to the Governance wiki!

Setting up as a user:

**1. Download the gov4git client desktop application:** https://github.com/gov4git/desktop-application
![image](https://github.com/BanklessDeSci/Governance/assets/150953662/13889bfe-47b7-4337-a38a-2eb2e3d1914b)



**2. Import your username, basic access token, and repository name**

See [How to create a GitHub personal basic access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic)

![image](https://github.com/BanklessDeSci/Governance/assets/150953662/abb836d1-2065-426f-8f2c-a4e5cd3fa56f)





**3. Once connected you will be able to view and vote on issues and pull requests**

![image](https://github.com/BanklessDeSci/Governance/assets/150953662/48933768-cdfc-4213-9997-7b1b52e4b207)


**4. All polls use quadratic voting**

![image](https://github.com/BanklessDeSci/Governance/assets/150953662/5c465317-cf96-439f-8c3b-ddf7d6ae7c36)



## Governing playbook

All governance operations performed through the GitHub UI will take effect in about two minutes.

Only GitHub users who are collaborators to the project and have maintainer or administrator permissions can perform governance operations.

Once an operation is performed, the system will respond to a GitHub issue with a confirmation comment.

## Issue prioritization

### Include any issue in prioritization polling

Apply the label `gov4git:prioritize` to the GitHub issue.

### Freeze polling on an issue

Lock the GitHub issue.

### Unfreeze polling on an issue

Unlock the GitHub issue.

## Membership

### Approve a membership request

Respond to the membership request GitHub issue with the comment `Approved`.

## Economics

### Issue credits to a user

Create a GitHub issue, labelled `gov4git:directive`, containing a sentence of the form:

```
Issue 30.5 credits to @user.
```

### Transfer credits from one user to another

Create a GitHub issue, labelled `gov4git:directive`, containing a sentence of the form:

```
Transfer 51 credits from @user1 to @user2.
```