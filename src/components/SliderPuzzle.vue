<template>
  <div>
    <h1>Swap the Images to Win</h1>
    <button @click="start" id="start-button">Start Game</button>
    <button @click="stop" id="stop-button">Quit</button>
    <!-- Timer -->
    <p>Elapsed Time: {{ elapsedTime }}</p>
    <!-- Winning message -->
    <h1 v-if="isWinning">You Have Won!!</h1>
    <!-- Shuffled puzzle -->
    <div class="row">
      <!-- Idividual image slice -->
      <div
        class="column"
        v-for="(s, index) of shuffledPuzzleArray"
        :key="s"
        @click="swap(index)"
      >
        <img :src="getImageUrl(s)" />
      </div>
    </div>
  </div>
</template>

<script>
// import moment library
import moment from "moment";

// We'll build the correct order dynamically from the asset folders

export default {
  name: "SliderPuzzle",
  props: {
    // puzzle selected by user to be played
    puzzleId: {
      type: String,
      default: "cut-easy",
    },
  },
  data() {
    return {
      // reactive properties (filled in mounted)
      correctPuzzleArray: [],
      // shuffled array will be generated after loading files
      shuffledPuzzleArray: [],
      assetContext: null,
      // store images selected by user
      // must be a max of two
      indexesToSwap: [],
      timer: undefined,
      startDateTime: new Date(),
      currentDateTime: new Date(),
    };
  },
  mounted() {
    this.loadPuzzleFiles();
  },
  computed: {
    isWinning() {
      // compares correct array to shuffled array
      for (let i = 0; i < this.correctPuzzleArray.length; i++) {
        // if order does NOT match
        if (this.correctPuzzleArray[i] !== this.shuffledPuzzleArray[i]) {
          // games continues
          return false;
        }
      }
      // if order DOES match
      // User wins
      return true; // isWinning message
    },
    elapsedDiff() {
      const currentDateTime = moment(this.currentDateTime);
      const startDateTime = moment(this.startDateTime);
      // time taken for completion
      return currentDateTime.diff(startDateTime);
    },
    elapsedTime() {
      // display in human readable format time
      return moment.utc(this.elapsedDiff).format("HH:mm:ss");
    },
  },
  methods: {
    loadPuzzleFiles() {
      // require contexts for each puzzle folder (webpack)
      const contexts = {
        "cut-easy": require.context("../assets/cut-easy", false, /\.(jpe?g|png)$/),
        "cut-medium": require.context("../assets/cut-medium", false, /\.(jpe?g|png)$/),
        "cut-hard": require.context("../assets/cut-hard", false, /\.(jpe?g|png)$/),
      };
      const ctx = contexts[this.puzzleId] || contexts["cut-easy"];
      this.assetContext = ctx;
      const files = ctx.keys().map((k) => k.replace("./", ""));
      // sort by the first number found in filename (handles names like "image_part_002 (2).jpg")
      const sorted = files.slice().sort((a, b) => {
        const na = (a.match(/(\d+)/) || [0, 0])[1];
        const nb = (b.match(/(\d+)/) || [0, 0])[1];
        return Number(na) - Number(nb);
      });
      this.correctPuzzleArray = sorted;
      this.shuffledPuzzleArray = [...sorted].sort(() => Math.random() - 0.5);
    },
    getImageUrl(file) {
      if (this.assetContext) return this.assetContext(`./${file}`);
      return require(`../assets/${this.puzzleId}/${file}`);
    },
    // method to enable user to swap thwo images that have been added to indexesToSwap array
    swap(index) {
      // check if timer is running
      if (!this.timer) return;
      // toggle selection: deselect if clicked again
      const existing = this.indexesToSwap.indexOf(index);
      if (existing !== -1) {
        this.indexesToSwap.splice(existing, 1);
        return;
      }
      if (this.indexesToSwap.length < 2) {
        this.indexesToSwap.push(index);
      }
      // swap the order of two indexes slected by user
      if (this.indexesToSwap.length === 2) {
        // destructure indexesToswap
        const [index1, index2] = this.indexesToSwap;
        // reverse order of indexes in array
        [this.shuffledPuzzleArray[index1], this.shuffledPuzzleArray[index2]] = [
          this.shuffledPuzzleArray[index2],
          this.shuffledPuzzleArray[index1],
        ];
        // empty indexesToSwap array so more items can be swapped
        this.indexesToSwap = [];
        // immediately check for win and stop timer
        if (this.isWinning) {
          this.recordSpeedRecords();
          this.stop();
        }
      }
    },
    // method to start the tiimer once the start button is clicked
    // slides are also re-shuffled
    start() {
      // reset timer
      this.resetTime();
      // (re)load files for the current puzzle and shuffle
      this.loadPuzzleFiles();
      // empty indexesToSwap array
      // allowing user to reselect items to be swapped
      this.indexesToSwap = [];
      // start timer
      this.timer = setInterval(() => {
        this.currentDateTime = new Date();
        // stop timer if user has won
        if (this.isWinning) {
          // record time
          this.recordSpeedRecords();
          this.stop();
        }
      }, 1000);
    },
    
    // rest timer once game has finished
    stop() {
      this.resetTime();
      if (this.timer) {
        clearInterval(this.timer);
        this.timer = null;
      }
    },
    // method to reset timer - on click
    resetTime() {
      this.startDateTime = new Date();
      this.currentDateTime = new Date();
    },
    // calculate score based on timing
    recordSpeedRecords() {
      // get times from local storage or return an empty array
      let records = JSON.parse(localStorage.getItem("records")) || [];
      const { elapsedTime, elapsedDiff } = this;
      // push times to records array
      records.push({ elapsedTime, elapsedDiff });
      // sort from fastest to slowest
      // top 10 will be recorded
      const sortedRecords = records
        .sort((a, b) => a.elapsedDiff - b.elapsedDiff)
        .slice(0, 10);
      // convert to a string to add to local stoarge
      const stringifiedRecords = JSON.stringify(sortedRecords);
      // add to local storage - Tile: records, payload: stringfiedRecords
      localStorage.setItem("records", stringifiedRecords);
    },
  },
  watch: {
    puzzleId() {
      this.loadPuzzleFiles();
    },
  },
};
</script>

<style scoped>
.row {
  display: flex;
  max-width: 70vw;
  flex-wrap: wrap;
  margin: auto;
  margin-bottom: 60px;
}
.column {
  flex-grow: 1;
  box-sizing: border-box;
  padding: 0;
  width: 33.3333%;
}
.column img {
  display: block;
  width: 100%;
  height: auto;
  aspect-ratio: 1 / 1;
  object-fit: cover;
}
@media (max-width: 768px) {
  .row[data-v-4a1f852f] {
    display: flex;
    max-width: 90vw;
    max-height: 90vh;
    flex-wrap: wrap;
    margin: auto;
    margin-bottom: 60px;
  }
  .column {
    width: 50%;
  }
}
</style>
