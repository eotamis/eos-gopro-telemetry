# CLAUDE.md - GoPro Telemetry Library

## Project Overview

**gopro-telemetry** is a JavaScript library that parses telemetry data from the GPMF (GoPro Metadata Format) track in GoPro cameras (Hero5 and later). It converts binary GPMF data into JavaScript objects and various export formats (GPX, KML, GeoJSON, CSV, MGJSON, VIRB).

- **Package name**: `gopro-telemetry`
- **Version**: 1.2.11
- **License**: ISC
- **Author**: Juan Irache Duesca

## Quick Commands

```bash
# Run all tests (builds first, then runs browser and node tests)
npm test

# Build browser bundle only
npm run build
```

## Codebase Structure

```
eos-gopro-telemetry/
├── index.js              # Main entry point - exports GoProTelemetry function
├── index.d.ts            # TypeScript type definitions
├── package.json          # Project configuration
├── jest.config.js        # Jest test configuration
├── code/                 # Core library source code
│   ├── parseKLV.js       # KLV (Key-Length-Value) binary parser
│   ├── parseV.js         # Value parser for different data types
│   ├── groupDevices.js   # Groups parsed data by device
│   ├── interpretKLV.js   # Applies transformations (scale, matrix)
│   ├── timeKLV.js        # Applies timing (GPS and MP4) to samples
│   ├── mergeStream.js    # Merges samples in sensor entries
│   ├── groupTimes.js     # Groups samples by time intervals
│   ├── smoothSamples.js  # Smoothing algorithm for samples
│   ├── decimalPlaces.js  # Precision control for numeric values
│   ├── processGPS.js     # GPS altitude correction and filtering
│   ├── filterWrongSpeed.js # Filters GPS samples with impossible speeds
│   ├── deviceList.js     # Returns list of device IDs and names
│   ├── streamList.js     # Returns list of stream keys and names
│   ├── mergeInterpretedSources.js # Merges multiple video files
│   ├── data/             # Static data and configuration
│   │   ├── keys.js       # GPMF key definitions and parsers
│   │   └── presetsOptions.js # Preset format configurations
│   ├── presets/          # Output format converters
│   │   ├── toGpx.js      # GPX format export
│   │   ├── toKml.js      # KML format export
│   │   ├── toGeojson.js  # GeoJSON format export
│   │   ├── toCsv.js      # CSV format export
│   │   ├── toMgjson.js   # Adobe After Effects format
│   │   └── toVirb.js     # Garmin VIRB format export
│   └── utils/            # Utility functions
│       ├── breathe.js    # Async yielding for long operations
│       ├── bigStr.js     # BigInt to string conversion
│       ├── deduceHeaders.js # Header deduction for samples
│       ├── findFirstTimes.js # Find first timestamps in data
│       ├── getOffset.js  # Calculate time offsets for merging
│       ├── getSpeed.js   # Calculate speed from GPS samples
│       ├── hero7Labelling.js # Hero7+ specific labeling
│       ├── padStringNumber.js # Number padding utilities
│       ├── reduceSamples.js # Sample reduction utilities
│       ├── rmrkToNameUnits.js # Remark to name/units conversion
│       └── unArrayTypes.js # Type array unwrapping
├── __tests__/            # Test suite
│   ├── node/             # Node.js tests (Jest)
│   └── browser/          # Browser tests (Jest + Puppeteer)
└── samples/              # Test data and examples
    ├── example.js        # Usage example
    ├── *.raw             # Raw GPMF data files for testing
    └── partials/         # JSON test fixtures
```

## Key Concepts

### GPMF Format
GoPro Metadata Format uses a KLV (Key-Length-Value) structure:
- **Key**: 4-character code (e.g., 'DEVC', 'STRM', 'GPS5')
- **Type**: Single character indicating data type
- **Size**: Size of each element
- **Repeat**: Number of elements
- **Value**: The actual data

### Processing Pipeline
1. **parseKLV** - Parse binary KLV data into nested JavaScript objects
2. **groupDevices** - Group data by device ID
3. **processGPS** - Apply GPS filtering and altitude correction
4. **interpretKLV** - Apply scale factors and matrix transformations
5. **timeKLV** - Calculate timestamps for each sample
6. **mergeStream** - Combine samples into sensor streams
7. **groupTimes** - Optionally group by time intervals
8. **smoothSamples** - Optionally smooth data
9. **presets** - Convert to output format (GPX, KML, etc.)

### Common Stream Types
- **GPS5**: GPS data (lat, lon, alt, 2D speed, 3D speed) - older cameras
- **GPS9**: GPS data with more fields - newer cameras (Hero11+)
- **ACCL**: Accelerometer (3-axis)
- **GYRO**: Gyroscope (3-axis)
- **CORI**: Camera orientation
- **GRAV**: Gravity vector
- **FACE**: Face detection data

## Development Guidelines

### Code Style
- CommonJS modules (`require`/`module.exports`)
- Async/await for asynchronous operations
- Use `breathe()` utility for long-running loops to prevent blocking
- Descriptive variable names using camelCase
- Comments for complex logic

### Testing

The project uses Jest with two test environments:

1. **Node tests** (`__tests__/node/`)
   - Test core functionality with raw GPMF data files
   - Use `slowBeforeAll` and `slowTest` for operations that may take time
   - Test data is in `samples/*.raw`

2. **Browser tests** (`__tests__/browser/`)
   - Test browser compatibility via Puppeteer
   - Uses esbuild bundle at `__tests__/browser/dist.js`

Example test pattern:
```javascript
const goproTelemetry = require('../../');
const fs = require('fs');

describe('Testing with hero7 file', () => {
  beforeAll(async () => {
    file = fs.readFileSync(`${__dirname}/../../samples/hero7.raw`);
    result = await goproTelemetry(
      { rawData: file, timing },
      { stream: 'ACCL', groupTimes: 1000 }
    );
  });

  test('groupTimes should simplify data samples', () => {
    expect(result['1'].streams.ACCL.samples.length).toBe(18);
  });
});
```

### Adding New Features

1. **New stream types**: Update `code/data/keys.js` and `index.d.ts`
2. **New export formats**: Add to `code/presets/` and register in `code/data/presetsOptions.js`
3. **New options**: Update `index.js`, `index.d.ts`, and `readme.md`

### Git Workflow

- Make changes to the **dev** branch
- Provide tests for new functionality
- Main branch is **master**

## Dependencies

### Runtime
- **binary-parser**: ^2.2.1 - Binary data parsing

### Peer (Optional)
- **egm96-universal**: ^1.1.0 - GPS altitude correction (ellipsoid to sea level)

### Development
- **esbuild**: Browser bundle generation
- **jest**: Test framework
- **jest-puppeteer**: Browser testing
- **puppeteer**: Headless Chrome for browser tests

## API Usage

### Basic Usage
```javascript
const goproTelemetry = require('gopro-telemetry');

// Input requires rawData (binary GPMF) and optional timing info
const result = await goproTelemetry(
  { rawData, timing },
  { stream: ['GPS5'], repeatSticky: true }
);
```

### Common Options
- `stream`: Filter by stream type (e.g., 'GPS5', 'ACCL', 'GPS')
- `device`: Filter by device ID
- `preset`: Output format ('gpx', 'kml', 'geojson', 'csv', 'mgjson', 'virb')
- `groupTimes`: Group samples by milliseconds or 'frames'
- `smooth`: Average adjacent samples for smoothing
- `GPSPrecision`: Filter out low-precision GPS samples
- `GPSFix`: Require minimum GPS lock type (0, 2, or 3)

### Multiple Files
```javascript
// Merge consecutive video files
const result = await goproTelemetry([
  { rawData: file1Data, timing: file1Timing },
  { rawData: file2Data, timing: file2Timing }
]);
```

## Known Issues and TODOs

See the readme.md "To-Do" section for current known issues including:
- removeGaps breaks joining streams in some conditions
- GroupTimes > 1000 with disableMerging produces large files
- Some timing accuracy issues between streams

## Important Notes for AI Assistants

1. **Binary data handling**: The library works with binary Buffer/Uint8Array data. Don't try to read .raw files as text.

2. **Async operations**: Most functions are async and use the `breathe()` utility to prevent blocking on large datasets.

3. **Type definitions**: The `index.d.ts` file contains comprehensive TypeScript types but notes it's incomplete for some stream types.

4. **Test data**: Sample .raw files in the `samples/` directory contain real GPMF data from various GoPro cameras.

5. **GPS stream selection**: Use 'GPS' as stream filter to auto-select the best available (GPS5 or GPS9 based on camera model).

6. **Timing object**: Required for many operations - contains frameDuration, videoDuration, start date, and sample timing info.

7. **Error handling**: Use the `tolerant` option to continue processing despite format mismatches.

8. **Performance**: For repeated processing of the same file, use `raw: true` to get parsed data, then pass it as `parsedData` for subsequent calls.
