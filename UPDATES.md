# Deprecation Updates and Modernization - December 2025

This document outlines all updates made to modernize the account-automation repository, addressing deprecated packages, runtime versions, and dependency management practices.

## Summary of Changes

All Lambda functions have been updated to use the latest stable AWS Lambda Python runtime, and all dependencies have been properly pinned to specific versions following security best practices.

---

## 1. Python Runtime Version Updates

### What Was Deprecated
- **Python 3.10** runtime for all three Lambda functions (AZrequester, EnableSupport, LimitIncrease)
- While Python 3.10 is still supported by AWS Lambda, it's not the latest stable version

### What It Was Updated To
- **Python 3.13** - Latest stable AWS Lambda supported runtime (released November 2024)

### Why The Change Was Necessary
- **Performance Improvements**: Python 3.13 includes significant performance enhancements over 3.10
- **Security**: Newer runtime receives the latest security patches and updates
- **Feature Enhancements**: Python 3.13 includes:
  - Improved error messages and debugging capabilities
  - Better memory management
  - Enhanced type hinting features
  - Performance optimizations in the interpreter
- **Future-Proofing**: Staying on the latest runtime ensures longer support lifecycle before eventual deprecation
- **AWS Best Practices**: AWS recommends using the latest stable runtime versions for Lambda functions

### Files Modified
- `template.yaml` - Lines 43, 57, 72 (Runtime fields for all three Lambda functions)

### Migration Notes
- **No Breaking Changes**: Python 3.13 is backward compatible with Python 3.10 code
- All existing code patterns and boto3 API calls remain fully compatible
- No code changes required in Lambda functions (app.py files)
- AWS automatically manages the runtime environment and includes boto3

---

## 2. Python Dependency Version Pinning

### What Was Deprecated
- **Unpinned dependency**: `requests` (without version specification)
- File: `AZRequesterLambda/requirements.txt`

### What It Was Updated To
- **Pinned dependency**: `requests==2.32.3`

### Why The Change Was Necessary
- **Security Best Practice**: Unpinned dependencies can introduce vulnerabilities if newer versions with security issues are automatically installed
- **Reproducibility**: Ensures consistent builds across all environments (dev, staging, production)
- **Stability**: Prevents unexpected breaking changes from automatic version updates
- **Compliance**: Many security frameworks require explicit version pinning for audit trails
- **Version 2.32.3 Improvements**:
  - Security fixes from 2.32.x series
  - Released May 29, 2024 (latest stable version)
  - Includes fixes for SSL/TLS connection handling

### Files Modified
- `AZRequesterLambda/requirements.txt`

### Migration Notes
- **No Breaking Changes**: The code doesn't actually import or use the requests library
- The library is available but not currently utilized in the AZRequesterLambda code
- Consider removing this dependency if not needed, or implement its usage if intended
- Compatible with Python 3.13 runtime

---

## 3. Code Analysis Results

### Lambda Function Code Review

#### AZRequesterLambda/app.py
- ✅ **No deprecated syntax found**
- ✅ **No deprecated boto3 API calls**
- Uses `boto3.client('support')` and `support.create_case()` - both current and supported
- Uses standard Python patterns compatible with Python 3.13
- Note: requirements.txt includes `requests` but the library is not imported or used

#### enable-support/app.py
- ✅ **No deprecated syntax found**
- ✅ **No deprecated boto3 API calls**
- Uses `boto3.client('support')` with `create_case()` and `describe_cases()` - all current
- No external dependencies required (boto3 is included in Lambda runtime)
- Standard Python patterns, fully compatible with Python 3.13

#### limit-increase/app.py
- ✅ **No deprecated syntax found**
- ✅ **No deprecated boto3 API calls**
- Uses `boto3.client('sts')` and `boto3.client('service-quotas')` - both current
- Service Quotas API calls (`get_service_quota`, `request_service_quota_increase`) are current and fully supported
- No external dependencies required
- Standard error handling patterns compatible with Python 3.13

### AWS SAM Template Analysis

#### template.yaml
- ✅ **No deprecated SAM syntax found**
- Uses `Transform: AWS::Serverless-2016-10-31` - This is the current and recommended SAM transform version
- All resource types are current:
  - `AWS::Serverless::Function` - Current
  - `AWS::Serverless::StateMachine` - Current
  - `AWS::IAM::Role` - Standard CloudFormation, current
  - `AWS::Logs::LogGroup` - Standard CloudFormation, current
  - `AWS::Events::Rule` - Standard CloudFormation, current
- All intrinsic functions used are current: `!Ref`, `!GetAtt`, `!Sub`, `!Join`, `Fn::GetAtt`
- IAM policies and managed policy ARNs are current

---

## 4. Additional Observations

### Commented Code
Both `AZRequesterLambda/app.py` and `enable-support/app.py` contain commented-out STS assume role code. This appears to be intentional for running the Lambda from the management/payer account rather than assuming roles in target accounts.

### Missing Requirements Files
- `enable-support/` directory has no requirements.txt (not needed - uses only boto3)
- `limit-increase/` directory has no requirements.txt (not needed - uses only boto3)

### Boto3 Version
Boto3 is automatically included and updated by AWS Lambda runtime. The Python 3.13 runtime includes a recent version of boto3 with support for all APIs used in this project.

---

## Testing Recommendations

1. **Build and Deploy Test**: Run `sam build` and `sam deploy` to ensure all changes work correctly
2. **Function Testing**: Test each Lambda function with sample events:
   - Test AZRequester with account creation event
   - Test EnableSupport with account creation event  
   - Test LimitIncrease with account creation event
3. **Step Function Testing**: Verify the entire Step Function workflow works end-to-end
4. **Regression Testing**: Ensure boto3 API calls function identically on Python 3.13

---

## Rollback Instructions

If any issues arise with Python 3.13 runtime:

1. Revert `template.yaml` changes:
   ```yaml
   Runtime: python3.10  # Change back from python3.13
   ```

2. Run `sam build && sam deploy` to redeploy with Python 3.10

The requests library version can remain pinned (2.32.3) even if rolling back the runtime, as it's compatible with Python 3.10.

---

## Future Recommendations

1. **Remove Unused Dependency**: Consider removing `requests` from requirements.txt if not needed
2. **Monitor AWS Announcements**: Watch for Python 3.14 availability and plan future upgrades
3. **Dependency Scanning**: Implement automated dependency vulnerability scanning (e.g., Dependabot, Snyk)
4. **Regular Updates**: Schedule quarterly reviews of dependencies and runtime versions
5. **Testing**: Add automated tests for Lambda functions to catch runtime compatibility issues early

---

## References

- [AWS Lambda Python 3.13 Announcement](https://aws.amazon.com/about-aws/whats-new/2024/11/aws-lambda-support-python-313)
- [Python 3.13 Release Notes](https://docs.python.org/3/whatsnew/3.13.html)
- [Requests Library 2.32.3 Release](https://pypi.org/project/requests/2.32.3/)
- [AWS Lambda Runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html)
- [AWS SAM Template Specification](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification.html)
