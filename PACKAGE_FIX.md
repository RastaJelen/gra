# Package.json Fix Instructions

## Current Status
✅ **The current package.json is actually working correctly**
- JSON syntax is valid
- TypeScript compilation passes  
- Build completes successfully
- All dependencies are properly installed

## Common Railway Deployment Issues

If you're seeing EINVALIDTAGNAME errors during Railway deployment, here are the typical fixes:

### 1. Version String Format Issues
Some deployment environments are strict about semantic versioning. The cleaned version (`package.json.clean`) removes caret prefixes which might help.

### 2. Node.js/NPM Version Compatibility
Added explicit engine requirements:
```json
"engines": {
  "node": ">=20.0.0",
  "npm": ">=10.0.0"
}
```

### 3. Build Process for Deployment
Added postinstall script to ensure build runs after dependency installation:
```json
"scripts": {
  "postinstall": "npm run build"
}
```

## If You're Still Getting Errors

1. **Copy the clean package.json**:
   ```bash
   cp package.json.clean package.json
   ```

2. **Test locally**:
   ```bash
   rm -rf node_modules package-lock.json
   npm install
   npm run build
   ```

3. **For Railway deployment**, ensure these environment variables are set:
   - `DATABASE_URL`: Your PostgreSQL connection string
   - `NODE_ENV`: production (Railway sets this automatically)

## Alternative: Use Yarn Instead of NPM

If npm continues to have issues, Railway also supports Yarn:

1. Add `yarn.lock` file:
   ```bash
   rm package-lock.json
   yarn install
   ```

2. Railway will automatically detect and use Yarn

## The Clean Package.json Improvements

- Removed caret prefixes from all version numbers
- Added explicit Node.js/NPM engine requirements
- Added repository information for better deployment tracking
- Added keywords for better discovery
- Added postinstall build step
- Cleaned up package name to "beer-pixel-game"

## Verification Commands

Run these to verify everything works:
```bash
# Check JSON validity
node -e "JSON.parse(require('fs').readFileSync('./package.json', 'utf8')); console.log('Valid JSON')"

# Check TypeScript
npm run check

# Check build
npm run build

# Check health endpoint
npm start & sleep 2 && curl http://localhost:5000/health && kill %1
```