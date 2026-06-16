# Reach & Frequency Analysis Dashboard

A comprehensive interactive dashboard for analyzing media campaign reach and frequency metrics.

## Features

### 📊 Key Metrics
- **Reach %**: Percentage of target audience exposed to the campaign
- **Average Frequency**: Average number of exposures per person
- **Effective Reach**: Percentage of audience exposed at minimum frequency threshold (3+)
- **GRPs (Gross Rating Points)**: Reach × Frequency
- **CPM**: Cost per thousand impressions
- **CPP**: Cost per rating point
- **CPR**: Cost per reach

### 📈 Visualizations

1. **Reach Curve**
   - Shows how reach increases with impressions
   - Uses logarithmic model for realistic diminishing returns
   - Helps optimize impression levels

2. **Frequency Distribution**
   - Bar chart showing distribution of exposure frequency
   - Multiple distribution models:
     - **Beta Distribution** (Realistic): Models real-world media exposure
     - **Normal Distribution**: Standard bell curve
     - **Exponential Distribution**: Heavy tail distribution
     - **Uniform Distribution**: Even spread

3. **Effective Reach Analysis**
   - Shows reach at different minimum frequency thresholds
   - Helps identify optimal frequency for campaign goals
   - Industry standard: 3+ exposures for effective reach

4. **Cost Efficiency**
   - Dual-axis chart showing CPM and Reach vs Budget
   - Helps optimize budget allocation
   - Shows relationship between spending and reach

## Usage

### Quick Start
1. Open `index.html` in any modern web browser
2. Adjust campaign parameters:
   - **Target Audience Size**: Total addressable market
   - **Total Impressions**: Number of ad impressions
   - **Budget**: Total campaign budget
   - **CPM**: Cost per thousand impressions
   - **Frequency Distribution**: Statistical model for exposure pattern
3. Click "Update Analysis" to refresh all charts and metrics

### Understanding the Metrics

#### Reach
The percentage or number of unique individuals exposed to your ad at least once.
- Formula: `Reach = 1 - e^(-k × Impressions/Audience)`
- Higher reach = broader audience coverage

#### Frequency
The average number of times people in your reach saw your ad.
- Formula: `Frequency = Impressions / Reach`
- Higher frequency = more repetition per person

#### Effective Reach
The percentage of audience exposed at least N times (typically 3+).
- Industry research shows 3+ exposures needed for message retention
- Balance reach vs frequency based on campaign goals

#### GRPs (Gross Rating Points)
Total impressions as a percentage of target audience.
- Formula: `GRPs = Reach % × Frequency`
- Standard media buying metric

#### CPM (Cost Per Mille)
Cost to reach 1,000 impressions.
- Formula: `CPM = (Budget / Impressions) × 1000`
- Lower CPM = more efficient media buy

#### CPP (Cost Per Point)
Cost to achieve one rating point (1% reach).
- Formula: `CPP = Budget / Reach %`
- Used for comparing media efficiency

## Distribution Models Explained

### Beta Distribution (Recommended)
- Most realistic for media campaigns
- Models the fact that some people are more exposed than others
- Skewed distribution with long tail
- Parameters: α=2, β=5

### Normal Distribution
- Bell curve centered around average frequency
- Good for theoretical analysis
- Less common in real-world campaigns

### Exponential Distribution
- Heavy concentration at low frequencies
- Long tail of highly exposed individuals
- Common in digital/social media

### Uniform Distribution
- Every frequency equally likely
- Theoretical baseline for comparison
- Rarely occurs in practice

## Technical Details

### Technologies Used
- Pure HTML/CSS/JavaScript
- Plotly.js for interactive charts
- No server required - runs entirely in browser

### Browser Requirements
- Modern browser with ES6 support
- JavaScript enabled
- Recommended: Chrome, Firefox, Safari, Edge

### Calculations

The dashboard uses statistical models to simulate realistic frequency distributions:

1. **Reach Curve**: Exponential saturation model
   ```
   Reach(i) = Audience × (1 - e^(-k×i))
   where i = impressions, k = 2.5 (decay constant)
   ```

2. **Frequency Distribution**: Generated using:
   - Beta distribution via acceptance-rejection sampling
   - Normal distribution via Box-Muller transform
   - Exponential distribution via inverse transform
   - Uniform distribution via linear congruential

3. **Effective Reach**: Count-based filtering
   ```
   EffectiveReach(n) = Count(frequency ≥ n) / Audience
   ```

## Use Cases

### Media Planning
- Compare different budget scenarios
- Optimize reach vs frequency trade-offs
- Justify media recommendations with data

### Campaign Analysis
- Evaluate campaign performance
- Identify over/under-exposed segments
- Calculate efficiency metrics

### Education & Training
- Teach reach/frequency concepts
- Demonstrate diminishing returns
- Show impact of different distributions

## Customization

### Modifying Parameters
Edit the default values in `index.html`:
```javascript
document.getElementById('targetAudience').value = "1000000"
document.getElementById('impressions').value = "5000000"
document.getElementById('budget').value = "50000"
document.getElementById('cpm').value = "10"
```

### Styling
All styles are contained in the `<style>` section. Key variables:
- Primary color: `#667eea`
- Secondary color: `#764ba2`
- Grid layout: CSS Grid with responsive breakpoints

### Adding Distribution Models
Add new models in the `calculateReachAndFrequency()` function:
```javascript
case 'custom':
    frequencies = generateCustomDistribution(targetAudience, avgFrequency);
    break;
```

## Future Enhancements

Potential additions:
- [ ] Data import/export (CSV, JSON)
- [ ] Multiple campaign comparison
- [ ] Historical tracking
- [ ] Advanced targeting scenarios
- [ ] Media mix modeling
- [ ] Seasonality adjustments
- [ ] Frequency capping simulation
- [ ] Cross-channel attribution

## License

MIT License - feel free to use and modify for your needs.

## Contributing

Contributions welcome! Areas of interest:
- Additional distribution models
- More sophisticated reach curves
- Real-world media data integration
- Mobile optimization
- Accessibility improvements

## References

- Nielsen Media Research - Reach & Frequency Methodology
- Advertising Research Foundation - Effective Frequency
- "Effective Frequency: The Relationship Between Frequency and Advertising Effectiveness" - Telmar
