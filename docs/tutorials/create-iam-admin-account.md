**Author**: Mohan Drey G. Tampon  
**Last Updated At**: 2025-12-18

Since we are using **AWS Organizations**, it is best practice to manage access through **AWS IAM Identity Center** rather than creating individual IAM users directly in the IAM service. IAM users can become difficult to manage and scale over time, especially across multiple accounts.

**AWS IAM Identity Center** provides a centralized console for managing users, groups, and permissions across all accounts in the organization. It simplifies access management, improves security, and makes it easier to enforce consistent policies as the organization grows.

## Step 1: Create an Administrator Permission Set
!!! note
    This can be skipped if there is already an Administrator Permission Set present

1. Sign in to the **AWS Management Console** using the **management account** of the AWS Organization
2. Navigate to **IAM Identity Center**
3. Select **Multi-account permissions**
4. Choose **Permission sets**
5. Click **Create permission set**

### Permission Set Configuration
- **Permission set type**: Predefined permission set
- **AWS managed policy**: `AdministratorAccess`
- **Description**: (optional, but recommended)
- **Session duration**: Configure according to your security requirements
- **Tags**: Add tags for filtering

![Permission Set](../assets/create-iam-admin-account/permission-set.png){ style="border: 1px solid #ddd; border-radius: 4px; padding: 5px;" }

![Permission Set Details](../assets/create-iam-admin-account/permission-set-details.png){ style="border: 1px solid #ddd; border-radius: 4px; padding: 5px;" }

Click **Next** then review the details. After reviewing, click **Create**.

## Step 2: Create an IAM Identity Center Groups
!!! note
    If the group already exists, this step can be skipped.

1. Navigate to **IAM Identity Center**
2. Select **Groups**
3. Click **Create group**

![IAM Identity Center Group Details](../assets/create-iam-admin-account/group-details.png){ style="border: 1px solid #ddd; border-radius: 4px; padding: 5px;" }

!!! note
    You can add users in this group if those users already exist.

### Group Configuration
- **Group Name**: Choose a clear, descriptive name (for example Clock Me Admin Group)
- **Description**: (optional, but recommended)

Complete the group creation process.

### Assign the Administrator Permission Set and Target Account to the Group
After creating the group:

1. Select the newly created group
2. Navigate to **AWS accounts**
3. Select the **target AWS account** within the AWS Organization
4. Select the `AdministratorAccess` **Permissions set**
5. Click the **Assign** to complete the setup

![Assign Account](../assets/create-iam-admin-account/assign-account.png){ style="border: 1px solid #ddd; border-radius: 4px; padding: 5px;" }

![Assign Permission](../assets/create-iam-admin-account/assign-permission.png){ style="border: 1px solid #ddd; border-radius: 4px; padding: 5px;" }

This assignment grants all users in the group administrator-level access to the selected AWS account.

## Step 3: Create an IAM Identity Center User

1. Navigate to **IAM Identity Center**
2. Select **Users**
3. Click the **Add User**

### Specify user details configuration

Provide the following information

  - **Username**: Enter appropriate username
  - **Password**: 
    - Generating a one time password, or
    - Send email to this user with password setup instructions (recommended)
  - **Email Address**
  - **First Name / Last Name**
  - **Display Name**: Automatically populated; typically just the first and last name of the user.
  
The following fields are **optional** and may be completed as needed:

  - **Contact methods**
  - **Job-related information**
  - **Address**
  - **Preferences**
  - **Additional attributes**

![Provide User Details](../assets/create-iam-admin-account/user-details.png){ style="border: 1px solid #ddd; border-radius: 4px; padding: 5px;" }

### Add the User to Groups and Complete Setup
1. Select one or more groups to which the user should belong (for example, the administrator group created earlier)
2. Click **Next**
3. Review the user details
4. Click **Add user** to complete the process

Once the user is created, an email will be sent to the user with instructions to set up their password. The email will also include a link to the IAM Identity Center access portal, which the user will use to sign in and access assigned AWS accounts and applications.