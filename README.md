## AWS Lambda Layer Creation (Python 3.11 – Pillow)

### Install Pillow into Lambda Layer Directory

pip install --platform manylinux2014_x86_64 --target=aws-layer/python/lib/python3.11/site-packages --implementation cp --python-version 3.11 --only-binary=:all: --upgrade pillow

### Create Layer Zip

cd aws-layer  
zip -r pillow-layer.zip python/

### Upload to AWS Lambda

- Go to AWS Lambda → Layers
- Create a new layer
- Upload pillow-layer.zip
- Select Python 3.11 as the compatible runtime

---

## Notes

- Lambda layers must use manylinux2014-compatible binaries
- The directory structure must start with `python/`
- Build the layer on Linux for best compatibility
