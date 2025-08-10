# Publishing to PyPI - Complete Guide

## Prerequisites

1. **Python 3.6+** installed on your system
2. **pip** and **setuptools** installed
3. **PyPI account** (create one at https://pypi.org/account/register/)
4. **TestPyPI account** (create one at https://test.pypi.org/account/register/)

## Step 1: Install Required Tools

```bash
pip install --upgrade pip setuptools wheel
pip install twine build
```

## Step 2: Update Package Information

Before publishing, make sure to update the following files with your actual information:

### In `setup.py`:
- `author_email`: Your actual email address
- `url`: Your actual GitHub repository URL
- `project_urls`: Your actual repository URLs

### In `pyproject.toml`:
- `authors.email`: Your actual email address
- `project.urls`: Your actual repository URLs

### In `topsis/__init__.py`:
- `__email__`: Your actual email address

## Step 3: Test Your Package Locally

```bash
# Build the package
python -m build

# Install the package locally to test
pip install dist/topsis_decision-1.0.0.tar.gz
```

## Step 4: Test on TestPyPI First

```bash
# Upload to TestPyPI
python -m twine upload --repository testpypi dist/*

# Test installation from TestPyPI
pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple/ topsis-decision
```

## Step 5: Publish to PyPI

```bash
# Upload to PyPI (only after testing on TestPyPI)
python -m twine upload dist/*
```

## Step 6: Verify Installation

```bash
# Install from PyPI
pip install topsis-decision

# Test the package
python -c "from topsis import Topsis; print('Package installed successfully!')"
```

## Important Notes

1. **Package Name**: The package name `topsis-decision` must be unique on PyPI. If it's taken, choose a different name.

2. **Version Numbers**: Each upload must have a unique version number. To update your package, increment the version in:
   - `setup.py`
   - `pyproject.toml`
   - `topsis/__init__.py`

3. **Credentials**: When uploading, you'll be prompted for your PyPI username and password.

4. **API Tokens**: For security, consider using API tokens instead of passwords:
   - Go to https://pypi.org/manage/account/token/
   - Create a new token
   - Use the token as your password

## Troubleshooting

### Common Issues:

1. **Package name already exists**: Choose a different name
2. **Version already exists**: Increment the version number
3. **Authentication failed**: Check your username/password or use API tokens
4. **Build errors**: Make sure all required files are present

### Useful Commands:

```bash
# Clean build artifacts
rm -rf build/ dist/ *.egg-info/

# Check package contents
tar -tzf dist/topsis_decision-1.0.0.tar.gz

# Validate package
python -m twine check dist/*
```

## Next Steps After Publishing

1. **Update Documentation**: Update your README with the correct installation command
2. **Create GitHub Release**: Tag your release on GitHub
3. **Monitor**: Check your package page on PyPI
4. **Maintain**: Respond to issues and update as needed

## Security Best Practices

1. Use API tokens instead of passwords
2. Never commit credentials to version control
3. Use `.gitignore` to exclude sensitive files
4. Regularly update dependencies

## Package Maintenance

To update your package:

1. Make your changes
2. Increment version numbers
3. Build new distribution: `python -m build`
4. Upload: `python -m twine upload dist/*`

Remember: You cannot overwrite existing versions on PyPI!
