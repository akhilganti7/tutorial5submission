// =====================================================================
// Task 1: Scope (rewritten with let and const)
// =====================================================================

/**
 * Works out the average grade of a list of assignments after late penalties,
 * and the id of the last assignment that was graded.
 *
 * Input: assignments - an array of objects shaped like
 *   { id: string, grade: number, daysLate: number }
 * Output: { average: number, lastGraded: string }
 */
function summarizeGrades(assignments) {
  let sum = 0;
  const count = assignments.length;

  //The late penalty is 20 percentage points per day,
  //not a percentage of the grade.
  const LATE_PENALTY_PER_DAY = 20;

  // Declared before the loop because it is still used after the loop ends
  // (block-scoped bindings made inside the loop would not exist out there).
  let assignment;

  for (let i = 0; i < count; i++) {
    assignment = assignments[i];
    let grade = assignment.grade;

    if (assignment.daysLate > 0) {
      const latePenalty = assignment.daysLate * LATE_PENALTY_PER_DAY;
      //The minimum grade allowed is 0.
      grade = grade - latePenalty >= 0 ? grade - latePenalty : 0;
    }
    sum += grade;
  }

  const lastGraded = assignment;
  return { average: sum / count, lastGraded: lastGraded.id };
}

// Example test
const assignments = [
  { id: "1234", grade: 80, daysLate: 2 },
  { id: "5678", grade: 50, daysLate: 0 },
  { id: "9876", grade: 30, daysLate: 2 },
];
console.log(summarizeGrades(assignments));


// =====================================================================
// Task 2: Closures
// =====================================================================

/**
letterCounter should return a function that takes a word and counts occurences
of a particular letter. Capitalization should be ignored only if the ignoreCapitalization
parameter is True.  For example:

letterCounter('a', false)

should return a function that takes a word and returns the number of occurences of
lowercase 'a' (but not uppercase 'A').

letter is guaranteed to be a single letter.
**/
let letterCounter = function (letter, ignoreCapitalization) {
    // When capitalization is ignored, compare everything in lowercase
    // so 'A' and 'a' count as the same letter.
    const targetLetter = ignoreCapitalization ? letter.toLowerCase() : letter;

    // Input: word - the string to search through.
    // Output: how many times the target letter appears in the word.
    return function (word) {
        const textToSearch = ignoreCapitalization ? word.toLowerCase() : word;
        let letterCount = 0;

        for (const character of textToSearch) {
            if (character === targetLetter) {
                letterCount++;
            }
        }
        return letterCount;
    }
}

/**
Closures are one way of protecting data associated with objects.
(We will see another way later.) If a variable should only be accessible
by the object's methods, this can be accomplished by declaring the variable
such that it's in the closure for the method.

makeCharacter will take a character name, an return an object
that includes the names as well as functions that modify two skill.
The skills themselves will *not* be properties, or they would be able
to be modified without using a method!

The character returned from makeCharacter should have both skill levels
start at 0.

The object that makeCharacter should return is included. Fill in
property values as necessary, but don't change the property names.
**/
function makeCharacter(characterName){
    /**
        two variables farmingSkill and fishingSkill should be accessible
        to levelUp and showSkill through a closure. Declare them in a way
        that this will be achieved.
    **/
    // These are local to makeCharacter, so only levelUp and showSkill
    // (which close over them) can read or change them.
    let farmingSkill = 0;
    let fishingSkill = 0;
    const MAX_SKILL_LEVEL = 10;

    /**
      If the skill is "farming", levelUp should increase farmingSkill by 1,
      up to a maximum of 10. If farming skill is already 10, do nothing.

      If the skill is "fishing", levelUp should increase fishingSkill by 1,
      up to a maximum of 10. If fishing skill is already 10, do nothing.

      Ignore any other input. Skill names should be lowercase and
      match exactly (i.e., "Farming" or "Fishing" should also be ignored).

      levelUp should not have a return statement.
    **/
    // Input: skill - the name of the skill to raise ("farming" or "fishing").
    let levelUp = function (skill){
        if (skill === "farming" && farmingSkill < MAX_SKILL_LEVEL) {
            farmingSkill++;
        } else if (skill === "fishing" && fishingSkill < MAX_SKILL_LEVEL) {
            fishingSkill++;
        }
    }

    /**
      If the skill is "farming", showSkill should return farmingSkill.

      If the skill is "fishing", showSkill should return fishingSkill.

      Otherwise, do not return anything.
    **/
    // Input: skill - the name of the skill to look up ("farming" or "fishing").
    let showSkill = function (skill){
        if (skill === "farming") {
            return farmingSkill;
        }
        if (skill === "fishing") {
            return fishingSkill;
        }
    }

    return {
        name: characterName,
        levelUp,
        showSkill
    }
}

// Lets the autograder load these functions with require() if it uses Node modules.
if (typeof module !== "undefined" && module.exports) {
    module.exports = { summarizeGrades, letterCounter, makeCharacter };
}
