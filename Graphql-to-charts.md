The server will wait for an XML request.  Make a query of the database based on mySchema and the query parameters (found in graphql's ui).  This information needs to be parsed into an array of arrays with pie slice name, value.

    app.use('/testQuery', (req, res) => {
      var query = '{ surveyRecords {EmploymentStatus} }';

      graphql(mySchema, query).then(result => {
        let allb = result
        let tallies = []
        allb.data.surveyRecords.forEach(function (elem) {
            let x = findIndex(elem, tallies)
            if (typeof x === 'number') {
              tallies[x][1] = tallies[x][1] + 1
            } else {
              tallies.push([elem.EmploymentStatus, 1])
            }
          })
        res.send(tallies)
      });
    });

    function findIndex (elem, tallies) {
      for (var i = 0; i < tallies.length; i++) {
        if (elem.EmploymentStatus === tallies[i][0]) {
          return i
        }
      }
      return 'the fail frog';
    }

The chart.js file (right now) is send the request, then waits for a response in the 2 if statements.  makeEduObj puts the array created and sent from the above code into the c3 generator functions.  That function assigns the completed c3.generator to var chart (which by magic) is picked up by c3 and used in the div id in index.html to render the chart

    function fillChartEdu() {
      var oReq = new XMLHttpRequest();
      var queryData;
      oReq.open("GET", "http://localhost:4000/testQuery");
      oReq.onload = function (data) {
        if (oReq.readyState === 4) {
          if (oReq.status === 200) {
            console.log(typeof data.target.response)
            console.log(makeEduObj(data.target.response));
            console.log(c3.generate(makeEduObj(data.target.response)));
            chart = c3.generate(makeEduObj(JSON.parse(data.target.response)));
        }
      }
    };
      oReq.send();
    }

    function makeEduObj(queryData) {
      return {
        data : {
          columns: queryData,
          type : 'pie',
          onclick:
            function () {chart.resize({height:700, width:700});},
            onmouseover: function (d, i) {  },
            onmouseout: function (d, i) { }
        },
        legend: {
          position: 'right'
        }
      };
    }

    var chart = fillChartEdu();

Right now to change what the chart displays, EmploymentStatus(in server.js) would need to be changed 3 times to the new query field.