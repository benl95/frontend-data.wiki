# Update pattern

I'm using D3.js in a React project. React and D3 both want to manipulate the DOM, so the key challenge is to how to break up the the responsibility for the DOM manipulation. The key is to draw a very clear line between the responsibilities between React and D3. 

For the updating pattern I chose to let React handle this, since React introduces the concept of state and lifecycle in a component. Since D3 is a javascript library for creating data visualization I let D3 handle the visualization of the data. In summary React is responsible for updating the data and D3 is responsible for visualizing the data in my component. 

```js

	constructor(props) {
		super(props);
		this.mainBarChart = this.mainBarChart.bind(this);
		this.state = { currentData: 'main' };
		this.ref = React.createRef();
	}

	componentDidMount() {
		this.mainBarChart();
	}

	componentDidUpdate() {
		this.mainBarChart();
	}

	mainBarChart() { 

		// Load in data dynamically
		const data =
			this.state.currentData === 'main'
				? this.props.MainData
				: this.props.MinorData;


		const xValue = (data) => data[this.props.xAxis];
		const yValue = (data) => data[this.props.yAxis];
}

render() {
				<div className="ButtonContainer">
					<button onClick={() => this.setState({ currentData: 'main' })}>
						{this.props.FirstButton}
					</button>
					<button onClick={() => this.setState({ currentData: 'minor' })}>
						{this.props.SecondButton}
					</button>
				</div>
}

``` 

In the code you can see that to load in data dynamically I initialize state and set the current data to `main`. The state of the component can either be `main` or `minor` depending on the button that is clicked. When a button is clicked the state of the component will be updated using the lifecycle method `componentDidUpdate()`. The two datasets I will be using will be passed as props to the component and the correct data will be used according to the state of the component. 

# Visualizing data

```js

mainBarChart() {
                // Set the margins and dimensions of the barchart
		const margin = { top: 20, right: 20, bottom: 20, left: 0 };
		const innerWidth = width - margin.left - margin.right;
		const innerHeight = height - margin.top - margin.bottom;

		// Set the ranges for x and y scales
		const xScale = scaleLinear()
			.domain([0, max(data, xValue)])
			.range([0, innerWidth]);

		const yScale = scaleBand()
			.domain(data.map(yValue))
			.range([0, innerHeight])
			.padding(0.1);

		// Define g
		const g = svg.attr(
			'transform',
			`translate(${margin.left}, ${margin.top})`
		);

		//	Set yScale and xScale ranges to Axes
		g.select('.AxisLeft').call(axisLeft(yScale));
		g.select('.AxisBottom')
			.call(axisBottom(xScale))
			.attr('transform', `translate(0, ${innerHeight})`);

		// Display rectangles on graph according to data
		g.selectAll('rect')
			.data(data)
			.join('rect')
			.transition()
			.duration(1000)
			.attr('dy', '1em')
			.attr('y', (data) => yScale(yValue(data)))
			.attr('width', (data) => xScale(xValue(data)))
			.attr('height', yScale.bandwidth());

		// Text label for y axis
		g.append('text')
			.attr('transform', 'rotate(-90)')
			.attr('y', -100)
			.attr('x', -140)
			.style('text-anchor', 'middle')
			.text(this.props.yAxisLabel);

		// Text label for x axis
		g.append('text')
			.attr(
				'transform',
				'translate(' + width / 2 + ' ,' + (height + margin.top + 20) + ')'
			)
			.style('text-anchor', 'middle')
			.text(this.props.xAxisLabel);
}

```

To create a barchart I use `scaleLinear()` and `scaleBand()` to set the ranges that should be used according to the data. The manipulate the svg I create a variable a `g` and set the margin left and top attributes on the svg element. Then I set the select the `g` variable and specify which ranges should be used for the barchart that have been specified in variables `xScale` and `yScale`. 

To actually create the rectangles for the barchart I use the `.join` method to create rectangles and specify what should be happening with the data on the `xScale` and `yScale`

# Things I updated after the first assesment

In the first assesment I managed to create a static barchart but the barchart wasn't interactive yet. For the re-examination I made the barchart interactive by coding a update pattern for the barchart. I also added labels to the barchart to make it more clear. 

# Sources

* [Making a Bar Chart with D3.js and SVG [Reloaded]](https://www.youtube.com/watch?v=NlBt-7PuaLk&ab_channel=CurranKelleher)
* [Axis Labels in v6](https://bl.ocks.org/d3noob/f46a355d35077a7dc12f9a97aeb6bc5d)
* Jonah Meijers - for helping me with the update pattern of the barchart. 

