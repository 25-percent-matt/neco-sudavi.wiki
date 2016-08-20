index.html needs a new div added for a new chart, this chart will show up on both the main page and when clicked, the big chart

      <div id="majorChart" class="individualCharts" ng-show="!showHide && pageNumber === 1"" ng-    click="loadBigFunction('>>>>>>>New show name, matches $scope.chartName<<<<<<<<')">
        <h4>Major</h4>
      </div>
      <div ng-show=">>>>>>>New show name, matches $scope.chartName<<<<<<<<" ng-click="returnHome()"     id=">>>>>>New Id<<<<<<<<"></div>


/public/chartData/chart_pie.js needs a new variables and a function call with these 2 parameters, query name and the bindto call (used by c3 to assign the chart to a div)

    var chartDegreeBig = makeGraphPrimary('SchoolDegree', '#chartDegreeBig');


/public/js/app.js needs a $scope.chartName (found in ng-show="" area, this can be a custom name, must be unique).  This scope.chartName needs to be added to the return home function, making it false and disapears.  The same scope.chartName needs to be added to the list of scopes at the bottom of this controller.

        counterApp.controller('divHideController', ['$scope', function($scope) {
            $scope.count = 0;
            $scope.loadBigFunction = function (chartSelected) {
              $scope.showHide = !$scope.showHide;
              $scope[chartSelected] = !$scope[chartSelected];
            };
            $scope.returnHome = function () {
              $scope.showHide = !$scope.showHide;
              $scope.chartDegreeBigShow = false;
              $scope.chartMajorBigShow = false;
              $scope.chartHasDebtBigShow = false;
            };
            $scope.showHide = false;
            $scope.pageNumber = 1;
            $scope.gotoNextPage = function() {
              $scope.pageNumber++;
            };
            $scope.testFrog = true;
            $scope.chartDegreeBigShow = false;
            $scope.chartMajorBigShow = false;
            $scope.chartHasDebtBigShow = false;
        }]);




Sorry this is so annoying to add new charts but using ng-show is tough to implement and even harder to change with only a few hours left