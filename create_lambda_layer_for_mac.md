# AWS Lambda Layer Creation Guide

## 1. Prerequisites

- Python installed on your system.
- AWS account with access to AWS Lambda.
- Terminal access.
- Confirm that your target Python version is supported by AWS Lambda before creating the layer.

## 2. Create the Layer Directory

Run:

```bash
mkdir -p ~/Desktop/aws-layer/python/lib/python3.15/site-packages
```

This creates the required directory structure:

```text
aws-layer/
└── python/
    └── lib/
        └── python3.15/
            └── site-packages/
```

## 3. Install Dependencies and Create ZIP

Run this single inline command:

```bash
python3.15 -m pip install --target ~/Desktop/aws-layer/python/lib/python3.15/site-packages markitdown && cd ~/Desktop/aws-layer && zip -r ~/Desktop/markitdown-layer.zip python
```

This command:
1. Installs the dependency into the layer directory.
2. Moves into the `aws-layer` directory.
3. Creates `markitdown-layer.zip` on your Desktop.

## 4. Verify the ZIP File

Check whether the ZIP was created:

```bash
ls -lh ~/Desktop/markitdown-layer.zip
```

Inspect its contents:

```bash
unzip -l ~/Desktop/markitdown-layer.zip | head -30
```

The ZIP must contain the `python/` directory at its root.

## 5. Upload the Layer to AWS Lambda

1. Open **AWS Console → Lambda → Layers**.
2. Click **Create layer**.
3. Enter the layer name: `markitdown-python315`.
4. Select **Upload a .zip file**.
5. Upload `markitdown-layer.zip`.
6. Select the compatible runtime and architecture.
7. Click **Create**.

## 6. Attach the Layer to a Lambda Function

1. Open your Lambda function.
2. Navigate to the **Layers** section.
3. Click **Add a layer**.
4. Select **Custom layers**.
5. Choose `markitdown-python315`.
6. Select the required version.
7. Click **Add**.

## 7. Important Notes

- The ZIP must contain the `python/` directory at its root.
- The Python version must match the Lambda runtime.
- The architecture must match your Lambda function.
- Native dependencies must be built for the Lambda-compatible Linux environment. Installing directly on macOS can produce incompatible binaries.
- Verify that Python 3.15 is available as an AWS Lambda runtime before using this layer.
- Direct ZIP upload has a 50 MB compressed limit. The combined uncompressed deployment package and layers must not exceed 250 MB.

## 8. Expected Output

| Item | Value |
|---|---|
| Layer directory | `~/Desktop/aws-layer/` |
| ZIP file | `~/Desktop/markitdown-layer.zip` |
| Layer name | `markitdown-python315` |
| Python directory | `python/lib/python3.15/site-packages/` |
